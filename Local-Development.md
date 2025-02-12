## TL;DR

Stelle sicher das die Datenbank gestartet und die Migrationen durchgeführt wurden.

```bash
make setup

# start infra components in docker image
make infra/up  

# Führe Migrationen aus
make migrate/reset && make migrate/up && make seed/up

make run        # execute binary
make run/live   # execute air for hot reload
make run/docker ENV=[dev,stage,prod] # execute over docker (default dev)
```

## Vorbereitung

Es werden folgende Dependencies benötigt, um das Backend zu starten:

- [Golang](https://go.dev/) als Programmiersprache (`>=go 1.23`)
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

> [!NOTE]  
> Es existieren verschiedene Versionen von `yq`. Es wird diese Version benötigt: https://github.com/mikefarah/yq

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
Unter https://github.com/getsops/sops/releases sind die Releases von `sops` zu finden. Die in diesem Moment letzte Version ist `v3.9.3` und kann mit folgenden Befehlen geladen werden

```
# Download the binary
curl -LO https://github.com/getsops/sops/releases/download/v3.9.3/sops-v3.9.3.linux.amd64

# Move the binary in to your PATH
mv sops-v3.9.3.linux.amd64 /usr/local/bin/sops

# Make the binary executable
chmod +x /usr/local/bin/sops
```

</details>

#### Nix
nix shell ist verfügbar (`nix develop`) :nerd_face: 

### macOS Setup

`make setup/macos` installiert mittels `brew` alle weiten benötigten Abhängigkeiten. Stelle sicher, das `brew` aktiv ist. https://brew.sh/

### Windows Setup
... (use WSL)

## Konfiguration

Die Konfigurationsdateien liegen unter `config/` und sind in diesen Repositorie verschlüsselt. Die Konfigurationen können mit `sops` entschlüsselt werden. Damit die Konfigurationen entschlüsselt werden können, muss der private Key vorhanden sein. Der private Key liegt an einem sicheren Ort (Vaultwarden) und kann von dort heruntergeladen werden. Der Key muss in der Datei `$XDG_CONFIG_HOME/age/keys.txt` hinterlegt werden.

```bash
make config/dec ENV=[dev,stage,prod]   # default dev
```

`make` entschlüsselt die Konfigurationen und legt sie unter `config/` ab. Wird die Konfiguration nicht entschlüsselt, wird die Anwendung nicht starten. Wird die Konfiguration angepasst, muss diese wieder verschlüsselt werden, damit sie in das Repository eingecheckt werden kann.

```bash
make config/all                      # verschlüsselt alle Konfigurationen
make config/enc ENV=[dev,stage,prod] # default dev
```

Weitere Informationen zu der Konfiguration sind im Wiki zu finden. (TODO: Link)

## Infrastruktur

Die Anwendung benötigt verschiedene Infrastrukturkomponenten, um zu funktionieren. Die Infrastrukturkomponenten sind in Docker Containern verpackt und können mittels `docker-compose` gestartet werden.

```bash
make infra/up   # startet die Infrastruktur
make infra/down # stoppt die Infrastruktur
```

Die Infrastruktur besteht aus folgenden Komponenten:

- `postgres` als Datenbank
- `pgadmin` als Datenbankverwaltung
- `valhalla`
- `ors`
- `vroom`

### Datenbank

Innerhalb der Infrastrukturkomponenten in Docker Compose wird eine Postgres Datenbank gestartet. Die Datenbank verwendet die Standardkonfigurationen und kann über `pgadmin` verwaltet werden. Die Datenbank wird mit den Migrationsdateien initialisiert.

```bash
make migrate/reset && make migrate/up && make seed/up
```

#### pgAdmin

Die Datenbank kann über `pgadmin` verwaltet werden. `pgadmin` ist ein Webinterface für die Verwaltung von Postgres Datenbanken. Das Webinterface ist unter `http://localhost:5050` erreichbar. ~~Die Zugangsdaten sind in der Konfiguration hinterlegt.~~

## Starten

### 🐳 Docker

Die Anwendung kann auch über Docker gestartet werden. Dazu wird das Docker Image gebaut und gestartet. Dies hat den Vorteil, dass die Anwendung in einer isolierten Umgebung läuft und keine Abhängigkeiten auf dem Hostsystem installiert werden müssen. Somit müssen keine Systemabhängigkeiten wie `proj` oder `geos` installiert werden.

### Vorbereitung

Um die Anwendung über Docker starten zu können, wird neben [Docker](https://www.docker.com/) noch die Konfigurationsdateien an der korrekten stelle liegen. Dazu wird `sops/age` benötigt im Zusammenhang mit den Private Key der Organisation, um die verschlüsselten Konfigurationsdateien aus dem Repo zu entschlüsseln, damit Docker damit arbeiten kann.

Die Anwendung kann auch über Docker gestartet werden. Dazu wird das Docker Image gebaut und gestartet. Dies hat den Vorteil, dass die Anwendung in einer isolierten Umgebung läuft und keine Abhängigkeiten auf dem Hostsystem installiert werden müssen. Somit müssen keine Systemabhängigkeiten wie `proj` oder `geos` installiert werden.

### Ausführung

Nachdem die Konfigurationsdatei vorhanden ist, kann der Prozess mit folgenden Befehl starten:

```bash
make run/docker ENV=[dev,stage,prod] # default dev
```

### 🚀 Local

Nun kann die Anwendung gestartet werden, wenn alle Konfigurationen wie Datenbank und Zugangsdaten eingerichtet sind. Gestartet wird die Go Anwendung mittels `go run main.go` oder mittels `air`. `air` bietet eine Hot Reload variante für Golang Anwendungen.

```bash
make run      # execute binary
make run/live # execute air for hot reload
```
