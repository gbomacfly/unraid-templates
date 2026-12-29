# Unraid-Vorlagen

[English](README.md) | Deutsch

Vorlagen für die [Unraid Community Applications](https://ca.unraid.net/).

| App | Beschreibung |
| --- | --- |
| [WatchYourLAN-gbomacfly](templates/watchyourlan-gbomacfly.xml) | Netzwerkscanner mit Weboberfläche, Fork von aceberg/WatchYourLAN. [Projekt](https://github.com/gbomacfly/WatchYourLAN) |

## Eine Vorlage testen, bevor sie in den Community Applications ist

Öffne auf deinem Unraid-Server ein Terminal und führe aus:

```sh
wget -O /boot/config/plugins/dockerMan/templates-user/my-WatchYourLAN-gbomacfly.xml \
  https://raw.githubusercontent.com/gbomacfly/unraid-templates/main/templates/watchyourlan-gbomacfly.xml
```

Öffne danach **Docker > Add Container** und wähle unter **Template** den Eintrag **WatchYourLAN-gbomacfly**. Prüfe die Schnittstelle und klicke auf **Apply**.

Die Vorlage wurde noch nicht auf einem echten Unraid-Server getestet. Wenn du sie ausprobierst, sag uns bitte, ob es geklappt hat, und melde Probleme in den [Issues von WatchYourLAN](https://github.com/gbomacfly/WatchYourLAN/issues).
