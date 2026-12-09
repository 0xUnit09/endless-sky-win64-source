SOURCE CODE COLLECTION
Endless Sky 0.11.4, Windows 64-bit build

This collection accompanies the file EndlessSky-win64-v0.11.4.zip, as published
by the Endless Sky project. SHA-256 of that file:
d795bf08472089ade412fa3d1167bb6f0ee0cb553025a930328d635de6364ccc

Each component remains under its own license. See the license files inside each
package. This collection is not affiliated with or endorsed by any of these
projects.

CONTENTS

  endless-sky/     Game source and assets, tag v0.11.4. Includes the CMake
                   files, vcpkg.json, vcpkg-configuration.json and overlays/.
  sdl2/            SDL 2.32.10
  glew/            GLEW 2.2.0
  libavif/         libavif 1.3.0
  libyuv/          libyuv, commit d98915a654d3564e4802a0004add46221c4e4348
  flac/            FLAC 1.5.0
  libogg/          libogg 1.3.6
  libpng/          libpng 1.6.50
  zlib/            zlib 1.3.1, including MiniZip (contrib/minizip)
  libjpeg-turbo/   libjpeg-turbo 3.1.2
  libmad/          libmad 0.16.4
  openal-soft/     OpenAL Soft 1.23.1
  gcc/             GCC 15.2.0, upstream GNU release

  build-recipes/vcpkg-ports/
                   Build recipes and patches for the libraries, from
                   microsoft/vcpkg at commit
                   a3476c776ee5604e46bc6f71845a5e35026e1865
  build-recipes/openal-soft-gcc-15-fix/
                   The OpenAL Soft recipe and patch used by Endless Sky 0.11.4,
                   in place of the vcpkg OpenAL Soft recipe
  build-recipes/endless-sky-cd.yaml
                   The project's release workflow at tag v0.11.4
                   (.github/workflows/cd.yaml)

  SHA256SUMS.txt   Checksums of the files in this collection

NOTES

  The libpng recipe has an optional "apng" feature that downloads an extra
  patch. The game does not request that feature, and the functions it adds were
  not found in the distributed libpng16.dll. The patch is not included.

  NOT INCLUDED
  - Source code for winpthreads and the MinGW-w64 runtime.
  - Any changes the MinGW-Builds toolchain makes to GCC. The gcc/ package is
    the upstream GNU release.
  - The vcpkg tool and its general helper ports (such as vcpkg-cmake), available
    from https://github.com/microsoft/vcpkg

  The game and libraries have not been rebuilt from this collection.
