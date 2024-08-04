## TL;DR
Stelle sicher das die Datenbank gestartet und eingerichtet ist.

```bash
go install github.com/vektra/mockery/v2@v2.43.2
go install github.com/swaggo/swag/cmd/swag@latest

go mod download
go generate

go run main.go # oder air für hot reload
```

## Vorbereitung
Es werden folgende Dependencies benötigt, um das Backend zu starten:

- [Golang](https://go.dev/) als Programmiersprache
- [Mockery](https://github.com/vektra/mockery) um Test Mocks zu generieren
- [swaggo/swag](https://github.com/swaggo/swag) um API Docs zu generieren

Die Installation ist vom verwendetet Betriebsystem abhängig und wird hier nicht weiter beschriebe (siehe Golang Doku). Die Tools können wie folgt installiert werden

```bash
go install github.com/vektra/mockery/v2@v2.43.2
go install github.com/swaggo/swag/cmd/swag@latest
```

> [!NOTE]
> Es ist wichtig, das im selben Projekt die identische Version von Mockery `v2.43.2` verwendet wird.

Anschließend können die Projekt spezifischen Abhängigkeiten mittels dem go Befehl installiert werden

```bash
go mod download
```

Anschließend können die benötigten Dateien wie Swagger definitionen oder Mapper genariert werden

```bash
go generate
```

## Datenbank
...weiter wenn DB steht