# KitchenOwl for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[KitchenOwl](https://github.com/TomBursch/kitchenowl)
— household shopping lists, recipes, meal
planning and expenses —
for TerraMaster NAS devices running TOS 7.0+.

Single container with no external database; the
SQLite database and uploads stay in the app data
folder. A random JWT secret is generated on
first start as `jwt-secret.txt` in the data
folder: keep the folder private. The first
visitor creates the owner (admin) account, so
set it up immediately; open registration stays
off. Packaged from the author's official
Docker Hub image, `tombursch/kitchenowl:v0.9.1`
(amd64 + arm64).

## License

KitchenOwl is released under the **AGPL-3.0**
license; see `upstream-LICENSE.txt`.

## First run

WARNING: the web interface is plain HTTP, so use
it only on a trusted LAN and never expose it to
the internet. The first download is about 357 MB.

## Package contents

The submitted package
(`kitchenowl-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `kitchenowl-fe2131art.lang`
and `kitchenowl-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
