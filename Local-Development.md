## TL;DR
Stelle sicher das die Datenbank gestartet und die Migrationen durchgeführt wurden.

```bash
make setup

# Führe Migrationen aus
make migrate/reset && make migrate/up && make seed/up 

make run      # execute binary
make run/live # execute air for hot reload
```

## Vorbereitung
Es werden folgende Dependencies benötigt, um das Backend zu starten:

- [Golang](https://go.dev/) als Programmiersprache

Die Installation ist vom verwendetet Betriebssystem abhängig und wird hier nicht weiter beschriebe [(siehe Golang Doku)](https://go.dev/). Die Tools können über `make` wie folgt installiert werden

```bash
make setup
```

Nun kann die Anwendung gestartet werden, wenn alle Konfigurationen wie Datenbank und Zugangsdaten eingerichtet sind. Gestartet wird die Go Anwendung mittels `go run main.go` oder mittels `air`. `air` bietet eine Hot Reload variante für Golang Anwendungen.

```bash
make run      # execute binary
make run/live # execute air for hot reload
```

## Konfiguration
TODO: `config.yaml` mit sops...

## Datenbank
TODO: Migrationen...