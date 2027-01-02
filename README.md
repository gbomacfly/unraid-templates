# Unraid templates

English | [Deutsch](README.de.md)

Templates for [Unraid Community Applications](https://ca.unraid.net/).

| App | Description |
| --- | --- |
| [groovelint](templates/groovelint.xml) | Finds problems in a music collection and fixes them: tags, covers, duplicates, sorting. [Project](https://github.com/gbomacfly/groovelint) |
| [WatchYourLAN-gbomacfly](templates/watchyourlan-gbomacfly.xml) | Network IP scanner with web GUI, fork of aceberg/WatchYourLAN. [Project](https://github.com/gbomacfly/WatchYourLAN) |

## Installation

WatchYourLAN is in [Community Applications](https://ca.unraid.net/apps/watchyourlan-gbomacfly-1wrcytp0dyb36x): open **Apps** on your Unraid server, search for **WatchYourLAN-gbomacfly** and click **Install**. The templates and the changes in the fork are written by an AI (Claude, Anthropic) and have not been reviewed line by line by a human.

## Trying a template before it is in Community Applications

On your Unraid server, open a terminal and run:

```sh
wget -O /boot/config/plugins/dockerMan/templates-user/my-WatchYourLAN-gbomacfly.xml \
  https://raw.githubusercontent.com/gbomacfly/unraid-templates/main/templates/watchyourlan-gbomacfly.xml
```

Then open **Docker > Add Container** and choose **WatchYourLAN-gbomacfly** under **Template**. Check the interface and click **Apply**.

For groovelint:

```sh
wget -O /boot/config/plugins/dockerMan/templates-user/my-groovelint.xml \
  https://raw.githubusercontent.com/gbomacfly/unraid-templates/main/templates/groovelint.xml
```

Choose **groovelint** under **Template**, check the folder with your music and click **Apply**.

The template of WatchYourLAN has been tested on a real Unraid server, the one of groovelint not yet. Please report problems in the issues of [WatchYourLAN](https://github.com/gbomacfly/WatchYourLAN/issues) or [groovelint](https://github.com/gbomacfly/groovelint/issues).
