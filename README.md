# Astro2001 — self-hosting archives

[Astro2001](https://www.astro2001.org) is a free planetarium that runs in the browser: real
astronomical calculations drawn on the sky, entirely client-side. It is a static web application —
no build step, no database, no server-side code — so hosting it yourself means unpacking one archive
into a folder that a web server serves.

This repository holds only those archives, one per version, attached to its
[releases](https://github.com/Ast2001fr/astro2001-dist/releases). The application's source is not
here.

## Download

```sh
curl -fLO https://github.com/Ast2001fr/astro2001-dist/releases/download/v4.2.1/astro2001-4.2.1.tar.gz
curl -fLO https://github.com/Ast2001fr/astro2001-dist/releases/download/v4.2.1/astro2001-4.2.1.tar.gz.sha256
shasum -a 256 -c astro2001-4.2.1.tar.gz.sha256
```

The latest version is always at
`https://github.com/Ast2001fr/astro2001-dist/releases/latest`.

## Install

The archive unpacks into one folder, `astro2001/`, about 135 MB, most of it star catalogues and
deep-sky pictures. Its `INSTALL-SERVER.md` has the full instructions. In short, for an nginx that
already serves an [OST](https://documentation.ostserver.fr) server:

```sh
sudo tar -xzf astro2001-4.2.1.tar.gz -C /var/www
sudo install -m 644 /var/www/astro2001/nginx/astro2001-headers.conf /etc/nginx/snippets/
# then, inside OST's server { } block:  include /var/www/astro2001/nginx/astro2001.conf;
sudo nginx -t && sudo systemctl reload nginx
```

Astro2001 is then at `http://<host>/astro2001/`. The nginx files are generated for each version:
replace them with every update, or the new version will not start.

## Licence

Astro2001's code is free software under the GNU General Public License, version 3 or later
(`LICENSE`, `COPYING`). Its catalogues and pictures are not: each keeps its source's terms, listed
in `NOTICE`. Three of them matter for anyone redistributing these archives:

- the deep-sky pictures in `img/dss/` and `img/dss-thumbs.webp` are cut from the **Digitized Sky
  Survey**, © California Institute of Technology, Anglo-Australian Observatory / STFC and
  Association of Universities for Research in Astronomy. The Mikulski Archive for Space Telescopes
  allows their free use for scientific and educational purposes, websites included, but **never in
  a for-profit product**: any redistribution tied to a paid product, advertising or in-app
  purchases needs the copyright holders' written permission first;
- the stars of magnitude 11 to 12 taken from **Gaia DR3** (in `data/stars12.bin`) and the map of the
  Milky Way (`img/textures/milkyway.webp`), made from Gaia DR4, come from data under CC BY-NC 3.0 IGO
  (Credit: ESA, Gaia DPAC): **no commercial use** without ESA's prior authorisation;
- a few files are in Astro2001 by their authors' leave only (the light-pollution map, the names of the
  World Asterisms Project): redistribute them within an unmodified Astro2001, nowhere else.

The star and deep-sky catalogues, derived from ATHYG and OpenNGC, are under CC BY-SA 4.0.
