Bei reinen Online- oder bei Hybridveranstaltungen nutzen wir Etherpad und Matrix zum Sammeln von Fragen. Als Chattool nutzen wir [Matrix](https://github.com/FrankfurtPM/GPW-Checklists/wiki/Join-Matrix-Chat). Darin können die Teilnehmer normal chatten, während der Vortragszeit aber Fragen mit "F:" kennzeichnen, z.B. "F: Gibt es den Beispielcode irgendwo zum herunterladen?". Wir haben einen [kleinen Fragebot](https://github.com/moseschmiedel/question-bot), der über Mattermost ebenfalls in dem Matrix-Kanal ist und diese Fragen in ein Etherpad schreibt.

Damit sind die Fragen und auch die Antworten in einem Pad gesammelt und können in der abschließenden Fragerunde beantwortet werden.

Für jeden Vortrag wird ein eigenes Etherpad erstellt, so dass die Fragen und Antworten immer thematisch passen.

# Installation und Konfiguration

In den folgenden Abschnitten wird beschrieben, wie die einzelnen Komponenten installiert und konfiguriert werden.

## Etherpad

## Mattermost

Mattermost kann verschiedenste Quellen und Ziele miteinander verbinden.

## Fragebot

Zuerst wird das Repository geklont:

```
git clone https://github.com/moseschmiedel/question-bot
```

Für den Fragebot werden einige zusätzliche Perl-Module benötigt. Diese können mit _cpanminus_ installiert werden:

```
cd question-bot
cpanm --installdeps .
```
