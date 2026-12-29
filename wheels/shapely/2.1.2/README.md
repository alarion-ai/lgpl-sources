# shapely 2.1.2: source of the LGPL code in its wheels

shapely is BSD-3-Clause, but its wheels ship the GEOS library (LGPL-2.1) as separate library files. Alarion ships the wheels from PyPI and did not modify these components.

## Archives

| File | What it covers | Licence | Wheel platform | Upstream URL | sha256 |
|---|---|---|---|---|---|
| `source/geos-3.13.1.tar.bz2` | GEOS 3.13.1, the source the wheel build downloads and compiles without patches | LGPL-2.1 | macOS arm64 and Windows x64 | https://download.osgeo.org/geos/geos-3.13.1.tar.bz2 | `df2c50503295f325e7c8d7b783aca8ba4773919cde984193850cf9e361dfd28c` |
| `source/shapely-2.1.2-git.tar.gz` | shapely source at tag 2.1.2, with the scripts that build GEOS into the wheels (ci/install_geos.sh and .cmd, .github/workflows/release.yml) | BSD-3-Clause | macOS arm64 and Windows x64 | https://github.com/shapely/shapely/archive/5fb639d1056888d135fe56bfaf750c9648addeec.tar.gz | `163cc73cb54e0b188520d34f568abc35752340ab21c6feeffc454344ff58e432` |

`index.json` also records how each checksum was checked.

## What this does not cover

- numpy, Python itself and the Microsoft C runtime.
- Linux wheels and any shapely version other than 2.1.2.

## How we know these are the sources

- shapely 2.1.2 .github/workflows/release.yml sets GEOS_VERSION 3.13.1, and ci/install_geos.sh and ci/install_geos.cmd download that archive from download.osgeo.org.

## Replacing GEOS

GEOS is a separate library file in the installed package, under `shapely/.dylibs` (macOS) or
`shapely.libs` (Windows), so a changed build can replace it. Build `geos-3.13.1` with CMake as
`ci/install_geos.sh` (or `.cmd`) in the shapely archive does. For a change in GEOS itself, replace
only the main library (`libgeos.3.13.1.dylib`, or `geos-<hash>.dll`), keeping its name. If you
also replace the C library (`libgeos_c` / `geos_c`), its reference to the main library must be
changed to the shipped name: `install_name_tool -change` then `codesign --force --sign -` on macOS;
on Windows, rebuild the wheel and run `delvewheel repair` as `.github/workflows/release.yml` does. You can also
rebuild shapely against your GEOS with `GEOS_CONFIG`, or `GEOS_INCLUDE_PATH` and
`GEOS_LIBRARY_PATH`, set.
Neither was tried by us.
