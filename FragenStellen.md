Bei reinen Online- oder bei Hybridveranstaltungen nutzen wir Etherpad und Matrix zum Sammeln von Fragen. Als Chattool nutzen wir [Matrix](https://github.com/FrankfurtPM/GPW-Checklists/wiki/Join-Matrix-Chat). Darin können die Teilnehmer normal chatten, während der Vortragszeit aber Fragen mit "F:" kennzeichnen, z.B. "F: Gibt es den Beispielcode irgendwo zum herunterladen?". Wir haben einen [kleinen Fragebot](https://github.com/moseschmiedel/question-bot), der über Matterbridge ebenfalls in dem Matrix-Kanal ist und diese Fragen in ein Etherpad schreibt.

Damit sind die Fragen und auch die Antworten in einem Pad gesammelt und können in der abschließenden Fragerunde beantwortet werden.

Für jeden Vortrag wird ein eigenes Etherpad erstellt, so dass die Fragen und Antworten immer thematisch passen.

# Installation und Konfiguration

In den folgenden Abschnitten wird beschrieben, wie die einzelnen Komponenten installiert und konfiguriert werden.

## Vorbereitung

Die Anwendungen laufen in der Regel auf Ubuntu-Maschinen. Für den Betrieb wird folgendes benötigt:

* Docker
* Perl >= 5.20
* Tools für die Installation von Modulen
* cpanminus

```
sudo apt-get install docker.io cpanminus build-essential
```

## Etherpad

Für Etherpad nutzen wir die [fertige Docker-Umgebung](https://github.com/ether/etherpad-lite/blob/develop/doc/docker.md). Das Etherpad wird in jedem Jahr vor dem Perl-/Raku-Workshop neu aufgesetzt.

```
docker pull etherpad/etherpad
```

Anschließend starten wir einen Container:

```
docker run --detach --restart=always --publish 80:9001 \
    -e "ADMIN_PASSWORD=somepassword" \
    -e "TITLE=Etherpad GPW<year>" \
    -e "EDIT_ONLY=true" \
    -e "SUPPRESS_ERRORS_IN_PAD_TEXT=true" \
    -e "DEFAULT_PAD_TEXT=Welcome to GPW<year>" \
    --name etherpad etherpad/etherpad
```

Mit _EDIT\_ONLY_, können nur über die API neue Pads erstellt werden. Das wählen wir, damit kein Unfug von irgendwelchen Bots getrieben werden kann.

### Erstellen der verschiedenen Etherpads

Das [Act!](https://act.yapc.eu) bietet für Mitglieder der Gruppe _talk\_admin_ die Möglichkeit, die eingereichten Vorträge zu exportieren. Dabei kommt eine CSV-Datei heraus, die als Basis für die Erstellung der Etherpads dient. Die Pads werden dann durch das Skript [create_etherpads.pl](https://github.com/FrankfurtPM/GPW-scripts/blob/master/schedule/create_etherpads.pl) erzeugt. Durch das Skript wird auch gleichzeitig eine YAML-Datei erzeugt, die für den Fragebot noch genutzt wird.

In dem Skript wird der _APIKEY_ der Etherpad-Instanz benötigt. Dazu lesen wir die Datei _APIKEY.txt_ im Container aus:

```
docker exec -it etherpad more APIKEY.txt
```

## Matterbridge

[Matterbridge](https://github.com/42wim/matterbridge) kann verschiedenste Quellen und Ziele miteinander verbinden. Auch hier nutzen wir das vorgefertigte Docker-Image:

```
docker pull 42wim/matterbridge:stable
```

Bevor wir den Docker-Container starten, müssen wir in einer _matterbridge.toml_-Datei die Verbindungen konfigurieren:

```toml
[[gateway]]
name="gateway1"
enable=true

[api.myapi]
BindAddress="127.0.0.1:4242"
Buffer=1000
RemoteNickFormat="{NICK}"

[matrix.gpw]
Server="https://matrix.org"
Login="gpw-fragebot"
Password="<frag_renee>"

[[gateway.inout]]
account="matrix.gpw"
channel="#<channel>:matrix.org"

[[gateway.inout]]
account="api.myapi"
channel="api"
```

Nachdem die Konfiguration angepasst ist, kann der Container gestartet werden:

```
docker run --detach --restart unless-stopped \
    --mount "type=bind,source=$(pwd)/matterbridge,target=/etc/matterbridge,readonly" \
    --name matterbridge \
    42wim/matterbridge:stable
```

## Fragebot

Zuerst wird das Repository geklont:

```
git clone https://github.com/moseschmiedel/question-bot
```

Für den Fragebot werden einige zusätzliche Perl-Module benötigt. Diese können mit _cpanminus_ installiert werden:

```
cd question-bot
sudo cpanm --installdeps .
```

Im nächsten Schritt müssen die Konfigurationsdateien erstellt werden. Das ist zum einen die Konfiguration für den Bot an sich:

_conf/bot.yml_:
```yaml
```

Der Inhalt für die Datei _conf/talks.yml_ sollte bereits mit dem Skript [create_etherpads.pl](https://github.com/FrankfurtPM/GPW-scripts/blob/master/schedule/create_etherpads.pl) erzeugt worden sein. Wenn nicht, dann jetzt das Skript ausführen und die erstellte Datei _talks.yml_ nach _conf/talks.yml_ kopieren.

Anschließend den Bot mit diesem Befehl starten:

```

```