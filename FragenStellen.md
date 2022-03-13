Bei reinen Online- oder bei Hybridveranstaltungen nutzen wir Etherpad und Matrix zum Sammeln von Fragen. Als Chattool nutzen wir [Matrix](https://github.com/FrankfurtPM/GPW-Checklists/wiki/Join-Matrix-Chat). Darin können die Teilnehmer normal chatten, während der Vortragszeit aber Fragen mit "F:" kennzeichnen, z.B. "F: Gibt es den Beispielcode irgendwo zum herunterladen?". Wir haben einen [kleinen Fragebot](https://github.com/moseschmiedel/question-bot), der über Matterbridge ebenfalls in dem Matrix-Kanal ist und diese Fragen in ein Etherpad schreibt.

Damit sind die Fragen und auch die Antworten in einem Pad gesammelt und können in der abschließenden Fragerunde beantwortet werden.

Für jeden Vortrag wird ein eigenes Etherpad erstellt, so dass die Fragen und Antworten immer thematisch passen.

# Installation und Konfiguration

In den folgenden Abschnitten wird beschrieben, wie die einzelnen Komponenten installiert und konfiguriert werden.

## Vorbereitung

Die Anwendungen laufen in der Regel auf Ubuntu-Maschinen. Für den Betrieb wird folgendes benötigt:

* Docker
* Perl >= 5.20
* cpanminus

```
sudo apt-get install docker.io cpanminus
```

## Etherpad

Für Etherpad nutzen wir die [fertige Docker-Umgebung](https://github.com/ether/etherpad-lite/blob/develop/doc/docker.md). Das Etherpad wird in jedem Jahr vor dem Perl-/Raku-Workshop neu aufgesetzt.

```
docker pull etherpad/etherpad
```

Anschließend starten wir einen Container:

```
```

Da wir kein eigenes Image bauen wollen, aber doch ein paar Einstellungen vornehmen wollen, gehen wir in den Container:

```
```

Zum Abschluss starten wir den Container neu, damit die Änderungen greifen:

```
```

### Erstellen der verschiedenen Etherpads

Das [Act!](https://act.yapc.eu) bietet für Mitglieder der Gruppe _talk\_admin_ die Möglichkeit, die eingereichten Vorträge zu exportieren. Dabei kommt eine CSV-Datei heraus, die als Basis für die Erstellung der Etherpads dient. Die Pads werden dann durch das Skript [create_etherpads.pl](https://github.com/FrankfurtPM/GPW-scripts/blob/master/schedule/create_etherpads.pl) erzeugt. Durch das Skript wird auch gleichzeitig eine YAML-Datei erzeugt, die für den Fragebot noch genutzt wird.

## Matterbridge

[Matterbridge](https://github.com/42wim/matterbridge) kann verschiedenste Quellen und Ziele miteinander verbinden.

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
