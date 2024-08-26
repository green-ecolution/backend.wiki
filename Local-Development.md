## TL;DR
Stelle sicher das die Datenbank gestartet und eingerichtet ist.

```bash
make setup

make run      # execute binary
make run/live # execute air for hot reload
```

## Vorbereitung
Es werden folgende Dependencies benötigt, um das Backend zu starten:

- [Golang](https://go.dev/) als Programmiersprache

Die Installation ist vom verwendetet Betriebsystem abhängig und wird hier nicht weiter beschriebe (siehe Golang Doku). Die Tools können wie über `make` wie folgt installiert werden

```bash
make setup
```

Nun kann die Anwendung gestartet werden, wenn alle Konfigurationen wie Datenbank und Zugangsdaten eingerichtet sind. Gestartet wird die Go Anwendung mittels `go run main.go` oder mittels `air`. `air` bietet eine Hot Reload variante für Golang Anwendungen.

```bash
make run      # execute binary
make run/live # execute air for hot reload
```

## Konfiguration
Wurde das Repository frisch geclonet, müssen eventuell einige Umgebungsvariablen gesetzt werden. Kopiere die `.env.example` zu `.env` und fülle die benötigten Felder aus. 

## Datenbank
...weiter wenn DB steht