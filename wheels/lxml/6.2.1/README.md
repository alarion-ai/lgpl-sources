# lxml 6.2.1: source of the LGPL code in its wheels

lxml is BSD-3-Clause, but its wheels have libiconv (LGPL-2.1-or-later) linked into the extension modules themselves. This bundle holds lxml and everything linked into it, so it can be rebuilt with a changed libiconv. Alarion ships the wheels from PyPI and did not modify these components.

## Archives

| File | What it covers | Licence | Wheel platform | Upstream URL | sha256 |
|---|---|---|---|---|---|
| `source/lxml-6.2.1-git.tar.gz` | lxml source at tag lxml-6.2.1, with its build scripts and the libxml2 and libxslt patches the Mac build applies (the PyPI sdist lacks build files) | BSD-3-Clause (some files differ, see LICENSES.txt inside) | macOS universal2 (arm64 and x86_64) and Windows x64 | https://github.com/lxml/lxml/archive/a5004e9b37769ef8d57671de3743f87ef8a5d59c.tar.gz | `8f5bd47bd0121b19ee3d38b73f1fedc0c9cc56f32ec23bbf851f6303364e206f` |
| `source/libiconv-1.18.tar.gz` | libiconv 1.18, linked into the Mac wheel | LGPL-2.1-or-later (the library; the iconv program in the archive is GPL) | macOS universal2 (arm64 and x86_64) | https://ftp.gnu.org/pub/gnu/libiconv/libiconv-1.18.tar.gz | `3b08f5f4f9b4eb82f151a7040bfd6fe6c6fb922efe4b1659c66ea933276965e8` |
| `source/libxml2-2.14.6.tar.xz` | libxml2 2.14.6, linked into the Mac wheel | MIT | macOS universal2 (arm64 and x86_64) | https://download.gnome.org/sources/libxml2/2.14/libxml2-2.14.6.tar.xz | `7ce458a0affeb83f0b55f1f4f9e0e55735dbfc1a9de124ee86fb4a66b597203a` |
| `source/libxslt-1.1.43.tar.xz` | libxslt and libexslt 1.1.43, linked into the Mac wheel | MIT | macOS universal2 (arm64 and x86_64) | https://download.gnome.org/sources/libxslt/1.1/libxslt-1.1.43.tar.xz | `5a3d6b383ca5afc235b171118e90f5ff6aa27e9fea3303065231a6d403f0183a` |
| `source/zlib-1.4.tar.gz` | zlib 1.4, linked into the Mac wheel | Zlib | macOS universal2 (arm64 and x86_64) | https://zlib.net/fossils/zlib-1.4.tar.gz | `02dd159783677a749c04adbdd02b55b8a2bcc7e054f51b76b549199a916ad584` |
| `source/libxml2-win-binaries-2026.11.23.tar.gz` | lxml/libxml2-win-binaries release 2026.11.23: the build script and the libiconv patch of the Windows libraries | BSD-3-Clause | Windows x64 | https://github.com/lxml/libxml2-win-binaries/archive/09829d8af2e63fff6891c7b9e1627fa53cb921b7.tar.gz | `82fe2fc6cce8dce19047bd18734eac75dbf5fcd9aca05021777225e721668f27` |
| `source/winlibs-libiconv-1.19-1.tar.gz` | libiconv 1.19 as packaged by winlibs (tag libiconv-1.19-1), linked into the Windows wheel | LGPL-2.1-or-later (the library; the iconv program in the archive is GPL) | Windows x64 | https://github.com/winlibs/libiconv/archive/accac417318a3eef7402685a268cab8037e62ba1.tar.gz | `431cc47e65488b929bdeb3688b773209eeb9dfd39584b4eb21fb39172398b839` |
| `source/winlibs-libxml2-2.11.9.tar.gz` | libxml2 2.11.9 with winlibs security fixes, linked into the Windows wheel | MIT | Windows x64 | https://github.com/winlibs/libxml2/archive/c8797dc3b7964fabdb94d0b3176afb461afbd40b.tar.gz | `e89cc6a0ce83cc94f247f5106f76fde8812dbef47142884b6b290f77b97274b6` |
| `source/winlibs-libxslt-1.1.45.tar.gz` | libxslt and libexslt 1.1.45 from winlibs, linked into the Windows wheel | MIT | Windows x64 | https://github.com/winlibs/libxslt/archive/c0076eaa6e0d1f99e01107e8db225a308eb1e543.tar.gz | `d687aaf48527e042d942dccbc74fbcd150588522305e63d3e91785d9b6590677` |
| `source/winlibs-zlib-1.4.tar.gz` | zlib 1.4 from winlibs, linked into the Windows wheel | Zlib | Windows x64 | https://github.com/winlibs/zlib/archive/cf7eb981cf4fce56a88608c68fd3f255a2c452c9.tar.gz | `b8ea45d68986dcffe144024e27d19de2f00629ca17be46f059c6b741d3535d81` |

`index.json` also records how each checksum was checked.

## What this does not cover

- Python itself and the Microsoft C runtime, which are not linked in from this source.
- Linux wheels, and any lxml version other than 6.2.1.
- The libiconv copy inside the packs' OpenCV (cv2) folder, which has its own source offer.

## How we know these are the sources

- The wheels on PyPI have the same sha256 as the assets of lxml's GitHub release lxml-6.2.1, built by lxml's workflow run https://github.com/lxml/lxml/actions/runs/46260964995 (tag commit a5004e9b).
- The Windows job of that run downloaded libxml2-2.11.9, libxslt-1.1.45, zlib-1.4 and iconv-1.19 (all `win64.msvc-194435230`) from release 2026.11.23 of lxml/libxml2-win-binaries; its submodules at that tag are the four winlibs commits above.
- The Mac job of that run used libiconv-1.18, libxml2-2.14.6, libxslt-1.1.43 and zlib-1.4.

## Rebuilding with a changed libiconv (macOS arm64)

Needed beforehand: the Xcode command line tools and a Python with `Cython>=3.3.2`, `setuptools`
and `wheel` installed. No network access is needed after that. From this directory:

    mkdir -p ~/lxml-rebuild && tar xzf source/lxml-6.2.1-git.tar.gz -C ~/lxml-rebuild --strip-components=1
    mkdir ~/lxml-rebuild/libs
    cp source/libiconv-1.18.tar.gz source/libxml2-2.14.6.tar.xz source/libxslt-1.1.43.tar.xz source/zlib-1.4.tar.gz ~/lxml-rebuild/libs/
    cd ~/lxml-rebuild
    STATIC_DEPS=true LXML_WITH_CYTHON=true ZLIB_VERSION=1.4 LIBICONV_VERSION=1.18 \
      LIBXML2_VERSION=2.14.6 LIBXSLT_VERSION=1.1.43 \
      CFLAGS="-arch arm64 -O3" LDFLAGS="-arch arm64" MACOSX_DEPLOYMENT_TARGET=11.0 \
      python setup.py bdist_wheel

The shipped wheel is universal2; these commands build the arm64 half only. The same sources produce
the x86_64 half.

We ran these steps on an Apple-silicon Mac (Python 3.14) with network access blocked, both with the
archives as they are and with a changed libiconv.

To use a modified libiconv, pack it again as `libs/libiconv-1.18.tar.gz` (top folder
`libiconv-1.18/`; on macOS use `COPYFILE_DISABLE=1 tar czf ...`, or the `._` files tar adds break
the build), delete the `libiconv-1.18.tar.gz` line from `ARCHIVE_HASHES` in
`buildlibxml.py` (otherwise the changed archive is rejected and a download is attempted), delete
`build/`, and run the same command. The wheel is written to `dist/`.

## Rebuilding on Windows

Not rebuilt or tested by us. These steps need the network: `download_and_extract_windows_binaries()`
in `buildlibxml.py` asks api.github.com for the latest release before it looks at local zips. To build
without it, delete the lines from the first `latest_release = read_latest_release()` up to, not
including, `if not os.path.exists(destdir)`. `Pscx` and the Python build tools also need a download.

The upstream steps: unpack `libxml2-win-binaries`, unpack the four
winlibs archives into its `libiconv/`, `libxml2/`, `libxslt/` and `zlib/` folders, run
`git apply --ignore-whitespace ..\libiconv.patch` inside `libiconv/` (the patch has LF line ends,
the files CRLF), then `build.ps1 -x64 -toolset 14.44` (Visual
Studio with MSVC 14.44, and the PowerShell module `Pscx`). Put the four zips from `dist/` into
lxml's `libs/` folder and build the wheel with `STATIC_DEPS=true`, `LIBICONV_VERSION=1.19`,
`LIBXML2_VERSION=2.11.9`, `LIBXSLT_VERSION=1.1.45`, `ZLIB_VERSION=1.4`. The libraries are built
with `/GL`, so lxml must be built with the same compiler version (upstream used
`_MSC_FULL_VER` 194435230), which is part of the zip file names.
