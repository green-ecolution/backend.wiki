## TL;DR
Stelle sicher das die Datenbank gestartet und die Migrationen durchgeführt wurden.

```bash
make setup

# Führe Migrationen aus
make migrate/reset && make migrate/up && make seed/up 

make run        # execute binary
make run/live   # execute air for hot reload
make run/docker ENV=[dev,stage,prod] # execute over docker (default dev)
```

## Vorbereitung
Es werden folgende Dependencies benötigt, um das Backend zu starten:

- [Golang](https://go.dev/) als Programmiersprache
- [Make](https://www.gnu.org/software/make/) als Build Helper
- [Docker](https://www.docker.com/) nicht zwingend benötigt aber stark empfohlen

Die Installation ist vom verwendetet Betriebssystem abhängig und wird hier nicht weiter beschriebe [(siehe Golang Doku)](https://go.dev/). Die Tools können über `make` wie folgt installiert werden. 

```bash
make setup       # unter linux
make setup/macos # unter macOS
make setup/ci    # setup für ci pipeline (enthält keine developer tools)
```

`make setup` installiert alle benötigten Tools. Weiter benötigten Abhängigkeiten, welche abhängig vom System sind, werden im nachfolgenden Kapitel beschrieben.

### Linux Setup
Unter Linux müssen noch zusätzlich weitere Dependencies installiert werden

<details>
  <summary><code><b>yq</b></code></summary>

```
wget https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64 -O /usr/bin/yq && \
  chmod +x /usr/bin/yq
```
</details>

<details>
  <summary><code><b>geos</b></code></summary>

#### Arch Linux
```
sudo pacman -S geos
```

#### Ubuntu
```
sudo apt install libgeos-dev
```

#### Alpine
```
apk add geos-dev
```
</details>

<details>
  <summary><code><b>proj</b></code></summary>

#### Arch Linux
```
sudo pacman -S proj
```

#### Ubuntu
```
sudo apt install libproj-dev
```

#### Alpine
```
apk add proj-dev
```
</details>

<details>
  <summary><code><b>sops/age</b></code></summary>

#### Arch Linux
```
sudo pacman -S sops age
```

#### Ubuntu
```
sudo apt install sops age
```
</details>

### macOS Setup
`make setup/macos` installiert mittels `brew` alle weiten benötigten Abhängigkeiten. Stelle sicher, das `brew` aktiv ist. https://brew.sh/

### Windows Setup
...

## Konfiguration
TODO: `config.yaml` mit sops...

## Datenbank
TODO: Migrationen...

## Starten
Nun kann die Anwendung gestartet werden, wenn alle Konfigurationen wie Datenbank und Zugangsdaten eingerichtet sind. Gestartet wird die Go Anwendung mittels `go run main.go` oder mittels `air`. `air` bietet eine Hot Reload variante für Golang Anwendungen.

```bash
make run      # execute binary
make run/live # execute air for hot reload
```