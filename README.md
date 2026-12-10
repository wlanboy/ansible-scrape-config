# ansible-scrape-config

Das Playbook liest auf allen Hosts eines Inventorys die lauschenden TCP-Ports von Java-Prozessen und
Prometheus-Exportern aus und schreibt daraus eine `scrape_configs`-Datei für Prometheus.

## Ablauf

1. `ss -ltnp` liefert die lauschenden TCP-Ports. Das Playbook läuft ohne `become` und nutzt nur Module aus
   `ansible.builtin`.
2. `ps x -ww -o pid=,args=` liefert die vollständigen Kommandozeilen der Prozesse des angemeldeten Users.
   Berücksichtigt werden nur Ports dieser Prozesse, auch wenn sich Ansible als root anmeldet. Java-Prozesse
   und Exporter müssen also unter dem Ansible-User laufen. Verglichen wird der Programmname
   aus `argv[0]`. Der Kernel-Prozessname taugt dafür nicht, weil der Kernel ihn nach 15 Zeichen abschneidet. Aus
   `postgres_exporter` wird `postgres_export`.
3. Jeder Port eines passenden Prozesses wird vom Host aus per HTTP auf die Pfade der Regel geprüft. Nur Ports,
   die Prometheus-Text (`# HELP`/`# TYPE`) liefern, werden übernommen. Dadurch fallen Anwendungs-, JMX- und
   Debug-Ports von Java-Prozessen heraus.
4. Auf dem Controller schreibt das Playbook `output/scrape_configs.yml` mit einem Job pro Exporter-Typ (`node_exporter`,
   `postgres_exporter`, …) und einem Job `java`. Jedes Ziel trägt die Labels `host` (Inventory-Name) und bei Java
   `app`.

Der App-Name eines Java-Prozesses kommt aus `-Dspring.application.name`, sonst aus dem Jar-Namen hinter
`-jar` (ohne Versionsnummer), sonst aus der Main-Klasse. Haben die Ziele eines Jobs unterschiedliche
Metrik-Pfade (etwa `/actuator/prometheus` und `/q/metrics`), steht der Pfad als `__metrics_path__` am Ziel
statt als `metrics_path` am Job.

## Verwendung

```bash
ansible-playbook scrape-config.yml
```

Auf den Zielhosts müssen `ss` (iproute2) und `ps` vorhanden sein.

Nützliche Extra-Variablen:

| Variable             | Standard                        | Zweck                                         |
|----------------------|---------------------------------|-----------------------------------------------|
| `scrape_hosts`       | `all`                           | Host-Muster bzw. Gruppe, die gescannt wird    |
| `scrape_config_dest` | `output/scrape_configs.yml`     | Zieldatei auf dem Controller                  |
| `scrape_interval`    | leer                            | setzt `scrape_interval` an jedem Job          |

Beispiel: `ansible-playbook scrape-config.yml -e scrape_hosts=app_servers -e scrape_interval=30s`

Die Datei lässt sich mit `promtool check config output/scrape_configs.yml` prüfen und per
`scrape_config_files` in die `prometheus.yml` einbinden oder in deren `scrape_configs` übernehmen.

## Konfiguration

Die Regeln und Schalter stehen in [group_vars/all.yml](group_vars/all.yml) und lassen sich pro Gruppe oder
Host überschreiben:

- `scrape_process_rules`: welche Programme als Ziel gelten (Regex auf den Programmnamen), Jobname und zu
  prüfende Pfade. Weitere Prozessarten (z. B. `prometheus`, `grafana`) kommen als zusätzliche Regel dazu.
- `scrape_probe`: HTTP-Prüfung an/aus. Ohne Prüfung wird jeder Port mit dem ersten Pfad der Regel übernommen.
- `scrape_include_loopback`: Ports, die nur auf 127.0.0.1/::1 lauschen, standardmäßig weglassen.
- `scrape_exclude_ports`: Ports, die nie aufgenommen werden.
- `scrape_address` (Host-Variable): Adresse, unter der Prometheus den Host erreicht. Standard ist
  `ansible_host`, sonst der Inventory-Name.

## Grenzen

- Geprüft wird nur `http://`. Exporter mit TLS oder Basic Auth werden nicht erkannt.
- Die Prüfung läuft auf dem Zielhost gegen die lokale Adresse. Ob Prometheus den Port durch Firewalls
  erreicht, prüft das Playbook nicht.
- Prozesse anderer User, etwa ein `node_exporter` unter einem eigenen Systemuser oder Container-Prozesse,
  findet das Playbook nicht. Ports, die per Docker veröffentlicht werden, gehören außerdem zu `docker-proxy`
  und passen auf keine Regel.
