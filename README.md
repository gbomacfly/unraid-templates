# Unraid templates

English | [Deutsch](README.de.md)

Templates for [Unraid Community Applications](https://ca.unraid.net/).

| App | Description |
| --- | --- |
| [WatchYourLAN-gbomacfly](templates/watchyourlan-gbomacfly.xml) | Network IP scanner with web GUI, fork of aceberg/WatchYourLAN. [Project](https://github.com/gbomacfly/WatchYourLAN) |

## Trying a template before it is in Community Applications

On your Unraid server, open a terminal and run:

```sh
wget -O /boot/config/plugins/dockerMan/templates-user/my-WatchYourLAN-gbomacfly.xml \
  https://raw.githubusercontent.com/gbomacfly/unraid-templates/main/templates/watchyourlan-gbomacfly.xml
```

Then open **Docker > Add Container** and choose **WatchYourLAN-gbomacfly** under **Template**. Check the interface and click **Apply**.

The template has not been tested on a real Unraid server yet. If you try it, please tell us how it went, and report problems in the [WatchYourLAN issues](https://github.com/gbomacfly/WatchYourLAN/issues).
