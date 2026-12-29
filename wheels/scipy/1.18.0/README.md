# scipy 1.18.0: source of the LGPL code in its wheels

SciPy's wheels carry libquadmath (LGPL-2.1-or-later according to SciPy's licence file and the GCC source headers). The macOS arm64 wheel ships it from GCC 13.4.0 as a separate library file. The Windows x64 wheel has the GCC 15.2.0 one linked into `scipy/odr/__odrpack.cp314-win_amd64.pyd`, so this bundle also holds SciPy's own source, to rebuild that module with a changed libquadmath. Alarion ships the wheels from PyPI and did not modify these components.

## Archives

| File | What it covers | Licence | Wheel platform | Upstream URL | sha256 |
|---|---|---|---|---|---|
| `source/gcc-13.4.0.tar.xz` | GCC 13.4.0, which contains libquadmath | LGPL-2.1-or-later (the libquadmath/ folder; other parts of GCC carry their own licences) | macOS arm64 | https://ftp.gnu.org/gnu/gcc/gcc-13.4.0/gcc-13.4.0.tar.xz | `9c4ce6dbb040568fdc545588ac03c5cbc95a8dbf0c7aa490170843afb59ca8f5` |
| `source/homebrew-gcc-13.4.0.diff` | the patch Homebrew applies to GCC 13.4.0 before building it (Apple Silicon support) | GPL-3.0-or-later (a patch to GCC) | macOS arm64 | https://raw.githubusercontent.com/Homebrew/homebrew-core/1cf441a0/Patches/gcc/gcc-13.4.0.diff | `60b22ae7f5f78b41e12c51d8c6e99ba933a7e124454fe8cdbff7200505167949` |
| `source/homebrew-gcc@13.rb` | the Homebrew formula (build recipe) of the bottle that holds the exact libquadmath the Mac wheel ships | BSD-2-Clause | macOS arm64 | https://raw.githubusercontent.com/Homebrew/homebrew-core/36f6d3a30a5f2d3c653bf90ca77425cfbbbfaadd/Formula/g/gcc@13.rb | `9d55a1c94e59d0d66bcfba5e93e19122ba740cfde6dc3a8aa69a637487b522c3` |
| `source/gcc-15.2.0.tar.xz` | GCC 15.2.0, which contains the libquadmath linked into the Windows wheel | LGPL-2.1-or-later (the libquadmath/ folder; other parts of GCC carry their own licences) | Windows x64 | https://ftp.gnu.org/gnu/gcc/gcc-15.2.0/gcc-15.2.0.tar.xz | `438fd996826b0c82485a29da03a72d71d6e3541a83ec702df4271f6fe025d24e` |
| `source/mingw-builds-recipe.tar.gz` | MinGW-Builds: the build scripts and the GCC patches (patches/gcc/) of the compiler distribution that built the Windows wheel | BSD-3-Clause (the patches carry the licence of what they patch) | Windows x64 | https://github.com/niXman/mingw-builds/archive/b1b3c822d3d8c83cba222f98b078d1921584b731.tar.gz | `816068677ff790fd97dc014243247508445b93ab09cf4f7ce6973bbcc4339202` |
| `source/scipy-1.18.0-git.tar.gz` | SciPy source at tag v1.18.0, with scipy/odr | BSD-3-Clause | Windows x64 | https://github.com/scipy/scipy/archive/54ef5423f2e4376230ec3bfda6912a07a50958e3.tar.gz | `627d28a7636fff59032f67917e4b51b8c7a2ad3289737ef567226ef4e9bb8e4f` |
| `source/scipy-release.tar.gz` | the workflow that built the SciPy 1.18.0 wheels on PyPI | BSD-3-Clause | macOS arm64 and Windows x64 | https://github.com/scipy/scipy-release/archive/b686f516cb0e0fbf573372af3c7b82eef25e27c0.tar.gz | `1ca256ca3667405704611d1578b4fe484d9f9c202950fb4975960e5277b16b24` |
| `source/scipy-submodule-array-api-compat.tar.gz` | SciPy 1.18.0 submodule subprojects/array_api_compat/array_api_compat, which its build requires | MIT | Windows x64 | https://github.com/data-apis/array-api-compat/archive/145bd7d3f41d0cf98f0a7f35ba7e255874dec948.tar.gz | `8fd06de6f965005cf8a3b275ce07b3a424a6a783ea79b7315ee7226fb3cb2fdf` |
| `source/scipy-submodule-array-api-extra.tar.gz` | SciPy 1.18.0 submodule subprojects/array_api_extra, which its build requires | MIT | Windows x64 | https://github.com/data-apis/array-api-extra/archive/02afc63f8133caad1bf8991eefffb1f8d13ca700.tar.gz | `fecd0af4f2c0bdc8d0ea63f883187bc993a0cbb4135dbd8e2cc64615024bcec7` |
| `source/scipy-submodule-boost-math.tar.gz` | SciPy 1.18.0 submodule subprojects/boost_math/math, which its build requires | BSL-1.0 | Windows x64 | https://github.com/boostorg/math/archive/c114cf4a6ae958ce87ed6db4d55c1db4ec0a9c74.tar.gz | `807688f4197e00112fb8f3ba2223eb71de6a427f528b985f5ffe1f284b83f304` |
| `source/scipy-submodule-cobyqa.tar.gz` | SciPy 1.18.0 submodule subprojects/cobyqa, which its build requires | BSD-3-Clause | Windows x64 | https://github.com/cobyqa/cobyqa/archive/69b7177b9febb9178a5f7a9d61200407f1f77d25.tar.gz | `d2e5bf006bbfe670387645dae3264b588ea3f30edfff6bee4d315aa12364a463` |
| `source/scipy-submodule-highs.tar.gz` | SciPy 1.18.0 submodule subprojects/highs, which its build requires | MIT | Windows x64 | https://github.com/scipy/HiGHs/archive/4f96ee8f40b2d3a46e00d6137d5eb31044680776.tar.gz | `562e3bfc1932d3280e2334e44a818cecf5b1ef8c8d11ef80e75f260b60ad633e` |
| `source/scipy-submodule-unuran.tar.gz` | SciPy 1.18.0 submodule subprojects/unuran, which its build requires | BSD-3-Clause | Windows x64 | https://github.com/scipy/unuran/archive/7e2344e93eb688acc430393c12228419fa130b9b.tar.gz | `af5395b88018c8a29c0ec6e4b576129a6209e8581334052e8f1192949a477a38` |
| `source/scipy-submodule-xsf.tar.gz` | SciPy 1.18.0 submodule subprojects/xsf, which its build requires | BSD-3-Clause | Windows x64 | https://github.com/scipy/xsf/archive/f7b85f505a94fd398024478d2e747b01dd2d7a6d.tar.gz | `7349fbd781be41fd750220cf6696bc0dc20fc3310d85a5a16a7f04674c58d0ff` |

`index.json` also records how each checksum was checked.

## Archives in parts

`source/gcc-15.2.0.tar.xz` is too big for GitHub, so it is stored in 2 parts. Join them:

    cat source/gcc-15.2.0.tar.xz.part-1 source/gcc-15.2.0.tar.xz.part-2 > source/gcc-15.2.0.tar.xz
    shasum -a 256 source/gcc-15.2.0.tar.xz   # 438fd996826b0c82485a29da03a72d71d6e3541a83ec702df4271f6fe025d24e

## What this does not cover

- The other libraries in the wheels, including OpenBLAS (`scipy.libs` on Windows), which does not contain libquadmath's tables.
- libgfortran and libgcc (GPL-3.0 with the GCC Runtime Library Exception), which need no source offer here, although the GCC archives above are their source too.
- The rest of the MinGW-Builds toolchain and MinGW-w64 runtime, and the build tools (NumPy, Meson, Cython, pybind11, Pythran, scipy-openblas32).
- Linux wheels, Windows ARM64 wheels and any SciPy version other than 1.18.0.
- GMP, MPFR, MPC, ISL and zstd, which GCC's build on macOS needs and the Homebrew formula takes from Homebrew. They are not part of libquadmath.
- The libquadmath copy inside the packs' OpenCV (cv2) folder, which has its own source offer.

## How we know these are the sources

- The wheel is scipy-1.18.0-cp314-cp314-macosx_14_0_arm64. SciPy 1.18.0 builds that wheel with the gfortran-13 preinstalled on the runner, which is Homebrew gcc@13.
- The LC_UUID of the shipped scipy/.dylibs/libquadmath.0.dylib (13842585-89B5-3A2B-9482-99F7B4DDE5BD) equals that of lib/gcc/13/libquadmath.0.dylib in the Homebrew gcc@13 13.4.0 arm64_sonoma bottle (rebuild 3, sha256 58d90b7b779a0d4e32ffa9a7bee9ab35f62670c589643cc5be0ff9df93d42feb). libgfortran and libgcc_s match it too.
- The Windows wheel on PyPI is attested to scipy/scipy-release run https://github.com/scipy/scipy-release/actions/runs/27802856230 (its build logs have expired). Its scipy/version.py names commit 54ef5423, the v1.18.0 tag, and scipy/__config__.py names gcc and gfortran 15.2.0.
- `__odrpack.cp314-win_amd64.pyd` carries the compiler mark "x86_64-posix-seh-rev1, Built by MinGW-Builds project" 15.2.0. All code of 17 members of libquadmath.a and at least 25 of libgfortran.a from the MinGW-Builds release 15.2.0-rt_v13-rev1 (https://github.com/niXman/mingw-builds-binaries/releases/tag/15.2.0-rt_v13-rev1, file x86_64-15.2.0-release-posix-seh-ucrt-rt_v13-rev1.7z, sha256 029bd02b5bce7c10fd9476165b3fe178239fe1838ad62516b5c3e0921bb283cf) occurs byte for byte in it, relocated addresses aside. This is the compiler preinstalled on the GitHub Windows Server 2025 runner image.
- That toolchain's build-info.txt lists gcc-15.2.0 with 11 patches; the recipe commit above, the last one before the toolchain was built on 2026-02-19, lists the same 11. None of them changes libquadmath or libgfortran.
- Of the 107 .pyd and .dll files under scipy/ and scipy.libs/ in the Windows wheel, `scipy/odr/__odrpack.cp314-win_amd64.pyd` is the only one holding a whole member of that libquadmath.a. (The OpenBLAS DLL contains parts of libgfortran, but no libquadmath member or table.)
- That workflow also puts an rtools45 folder on PATH; the compiler marks show it was not the compiler used for this module.

## Replacing libquadmath on macOS

libquadmath is a separate library file (`scipy/.dylibs/libquadmath.0.dylib`), so a changed build can
replace it: apply `homebrew-gcc-13.4.0.diff` to the GCC source with `patch -p1`, configure and build
GCC as the formula does, and copy `libquadmath.0.dylib` over the shipped file, setting its install
name to the shipped one (`install_name_tool -id`) and signing it (`codesign --force --sign -`).
GCC's build also needs GMP, MPFR, MPC, ISL and zstd, which the formula takes from Homebrew; they are
not part of libquadmath and are not in this bundle. Not tried by us.

## Rebuilding the Windows module with a changed libquadmath

On Windows there is no libquadmath file to swap: it is inside
`scipy/odr/__odrpack.cp314-win_amd64.pyd`, linked statically (`scipy/meson.build` passes `-static`).
Replacing it means building a new libquadmath and building that module again. **We did not rebuild
or test this.** The steps, following upstream:

1. Build the toolchain with your change. Unpack `mingw-builds-recipe.tar.gz` and, as its
   `README.md` describes (MSYS2 on Windows), run `build` with the arguments below plus `--fetch-only`
   (it downloads GCC, a host MinGW 14.2.0 and all other components, which are not in this bundle),
   edit `<buildroot>/src/gcc-15.2.0/libquadmath/`, then run it again without `--fetch-only` (it does
   not unpack GCC again, so your edit stays). The arguments are those of the original build with its
   build folder, job count and `--bin-compress` left out (add your own `--buildroot=<buildroot>`):
   `--mode=gcc-15.2.0 --rev=1 --with-default-msvcrt=ucrt
   --rt-version=v13 --threads=posix --exceptions=seh --arch=x86_64
   --enable-languages=c,c++,fortran`. (Shorter: in the released toolchain
   (https://github.com/niXman/mingw-builds-binaries/releases/tag/15.2.0-rt_v13-rev1), build only
   libquadmath from the GCC source and replace `libquadmath.a`.)
2. Unpack `scipy-release.tar.gz`, and SciPy into a folder `scipy-src/` inside it
   (`tar xzf scipy-1.18.0-git.tar.gz -C scipy-src --strip-components=1`). Then unpack each
   `scipy-submodule-*.tar.gz` the same way into the folder of `scipy-src/` named for it in the table.
3. Put that toolchain first on `PATH` and build the wheel as `.github/workflows/wheels.yml` in the
   scipy-release folder does (cibuildwheel, Python 3.14). `cibuildwheel.toml` and
   `tools/wheels/cibw_before_build.sh` are in the scipy-release folder (not the copy of that script in
   `scipy-src/`); `requirements/openblas.txt` (the `scipy-openblas32` pin) is in `scipy-src/`; pip
   downloads the build tools.
4. Copy the new `__odrpack.cp314-win_amd64.pyd` over the installed one.
