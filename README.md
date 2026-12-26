# Legado FHD

**A Full HD skin for Enigma2 where the colours follow the programme you are watching.** It comes with its own plugin, so you change everything with the remote.

OpenATV and OpenSPA 8.x, one package for both · English, Spanish, German, French and Italian

### [⬇ Download the latest version](https://github.com/lur-can-h2o/Legadofhd/releases/latest)

![Two info bars, each with the colours of its programme](IMG_3227.jpeg)

## What it does

- **Automatic colour.** Bars and windows take their tone from the artwork of the programme. Prefer a fixed colour? There are eight palettes.
- **Its own artwork engine.** Covers and backdrops for live TV and the guide, with no other plugin needed.
- **Many styles** for the info bar, second info bar, channel list, menus, guide, player and volume.
- **Matching look** for E2iPlayer, XStreamity and OAWeather.
- **Drawn boot images** to choose from.
- **Updates from the remote.** It tells you when there is a new version and asks before installing.

![Channel guide with artwork](IMG_3228.jpeg)

![Channel list](IMG_3229.jpeg)

![Styles in the Legado FHD plugin](IMG_3230.jpeg)

## Install

1. Download the `.ipk` from the [latest release](https://github.com/lur-can-h2o/Legadofhd/releases/latest).
2. Copy it to `/tmp` on the receiver.
3. Run `opkg install /tmp/enigma2-plugin-skins-legadofhd_*_all.ipk`
4. Go to Menu › Settings › System › Skin, choose **LegadoFHD** and restart the GUI.

Make a backup of your settings before installing any skin.

## First steps

1. Open **Plugins › Legado FHD › Styles** and press OK on **Everything in H2O style**.
2. In **Appearance**, choose your palette with left and right.
3. Press GREEN to apply, and restart the GUI.

RED opens the help. To update later, press BLUE in the plugin. Your settings are kept.

## Good to know

- Tested on Vu+ Uno 4K SE (OpenATV) and Vu+ Zero 4K (OpenSPA). On other models, please tell me how it goes.
- Channel logos are not included: use your own picons.
- A free [TMDB](https://www.themoviedb.org/) key is optional. It finds more artwork.

## If the GUI does not start

Go back to the default skin with these commands:

    init 4
    sed -i '/^config.skin.primary_skin/d' /etc/enigma2/settings
    init 3

## Problems or ideas

Write in the [forum thread](https://www.linuxsat-support.com/thread/164569-legado-fhd-full-hd-skin-with-live-programme-artwork-openatv-openspa/) or open an [issue](https://github.com/lur-can-h2o/Legadofhd/issues). Tell me your receiver model, your image and version, and add a photo of the screen.

## En español

Legado FHD es una skin Full HD para OpenATV y OpenSPA 8.x. Los colores cambian según la carátula del programa, y todo se elige con el mando desde su propio plugin.

Descarga el `.ipk` de la [última versión](https://github.com/lur-can-h2o/Legadofhd/releases/latest), súbelo a `/tmp` e instálalo con `opkg install /tmp/enigma2-plugin-skins-legadofhd_*_all.ipk`. Después elige **LegadoFHD** en Menú › Ajustes › Sistema › Skin y reinicia la interfaz.

Para empezar: Plugins › Legado FHD › Estilos › **Todo en Estilo H2O**, y VERDE para aplicar. Si ya la tienes, actualiza con AZUL dentro del plugin.

---

This product uses the TMDB API but is not endorsed or certified by TMDB. Channel logos and programme images in the screenshots belong to their owners.

© @lur_can · All rights reserved. Ask for permission before copying or redistributing.
