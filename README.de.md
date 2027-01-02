# Unraid-Vorlagen

[English](README.md) | Deutsch

Vorlagen für die [Unraid Community Applications](https://ca.unraid.net/).

| App | Beschreibung |
| --- | --- |
| [groovelint](templates/groovelint.xml) | Findet Probleme in einer Musiksammlung und behebt sie: Tags, Cover, Duplikate, Sortierung. [Projekt](https://github.com/gbomacfly/groovelint) |
| [WatchYourLAN-gbomacfly](templates/watchyourlan-gbomacfly.xml) | Netzwerkscanner mit Weboberfläche, Fork von aceberg/WatchYourLAN. [Projekt](https://github.com/gbomacfly/WatchYourLAN) |

## Installation

WatchYourLAN ist in den [Community Applications](https://ca.unraid.net/apps/watchyourlan-gbomacfly-1wrcytp0dyb36x): Öffne auf deinem Unraid-Server **Apps**, suche nach **WatchYourLAN-gbomacfly** und klicke auf **Install**. Die Vorlagen und die Änderungen im Fork schreibt eine KI (Claude, Anthropic), kein Mensch hat sie Zeile für Zeile geprüft.

## Eine Vorlage testen, bevor sie in den Community Applications ist

Öffne auf deinem Unraid-Server ein Terminal und führe aus:

```sh
wget -O /boot/config/plugins/dockerMan/templates-user/my-WatchYourLAN-gbomacfly.xml \
  https://raw.githubusercontent.com/gbomacfly/unraid-templates/main/templates/watchyourlan-gbomacfly.xml
```

Öffne danach **Docker > Add Container** und wähle unter **Template** den Eintrag **WatchYourLAN-gbomacfly**. Prüfe die Schnittstelle und klicke auf **Apply**.

Für groovelint:

```sh
wget -O /boot/config/plugins/dockerMan/templates-user/my-groovelint.xml \
  https://raw.githubusercontent.com/gbomacfly/unraid-templates/main/templates/groovelint.xml
```

Wähle unter **Template** den Eintrag **groovelint**, prüfe den Ordner mit deiner Musik und klicke auf **Apply**.

Die Vorlage von WatchYourLAN wurde auf einem echten Unraid-Server getestet, die von groovelint noch nicht. Melde Probleme bitte in den Issues von [WatchYourLAN](https://github.com/gbomacfly/WatchYourLAN/issues) oder [groovelint](https://github.com/gbomacfly/groovelint/issues).
