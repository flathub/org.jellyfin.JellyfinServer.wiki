# Development: How build the Flatpak on your workstation?

## Short Summary

Use the provided `Makefile`:
```bash
make
```

How is the Flatpak updated on GitHub?
Please [refer to the FAQ](../wiki/FAQ-%E2%80%94-Frequently-Asked-Questions#how-is-the-flatpak-updated-on-github).

## Detailed explanation

* Prerequisites:
    * [Setup](https://flathub.org/setup) Flatpak and Flathub with `--user` scope
    * Install [pipx](https://pipx.pypa.io/stable/installation/)
    * Install support packages for building ARM64 on x86_64 (optional)
      - Debian: `apt install -y binfmt-support qemu-user-static`
    * Install and configure [GitHub CLI](https://cli.github.com/) (optional)
      - Used for uploading builds as releases to your fork
      - Comment respective sections in the `Makefile` if you don't want to use GitHub CLI at all
* Remove old build-artifacts: `make reset`
* Run `make` to (re)-create all needed files
* Run `make pkg-arm64 && make bundle` to create an ARM64 build
* Run `make release` to publish a release on your fork (optional)
* Quality control (optional)
    * Run `make lint` to check for linting issues
    * Run `make check-meta` to check for meta info compliance issues

## Components and dependencies

- Total count: 30 (excluding fftw3f)
- Manual updates:  x264, zvbi
- Special version patterns: clinfo
- Vulkan SDK: 1.3.296.0 (spirv-tools, spirv-headers, glslang, vulkan-tools, vulkan-headers, volk)

List:

- shared-modules/linux-audio/fftw3f.json
- https://github.com/OCL-dev/ocl-icd.git
  - https://github.com/KhronosGroup/OpenCL-Headers.git
- https://launchpad.net/ubuntu/+archive/primary/+sourcefiles/intel-mediasdk/22.5.4-1ubuntu1/intel-mediasdk_22.5.4.orig.tar.gz
- https://github.com/intel/libvpl.git
- https://github.com/intel/vpl-gpu-rt.git
- https://github.com/acoustid/chromaprint.git
- https://github.com/OpenMPT/openmpt.git
- https://github.com/libass/libass.git
- https://code.videolan.org/videolan/libbluray.git
- https://github.com/google/shaderc.git
- https://github.com/KhronosGroup/SPIRV-Tools.git
- https://github.com/KhronosGroup/SPIRV-Headers.git
- https://github.com/KhronosGroup/glslang.git
- https://github.com/haasn/libplacebo.git
- https://github.com/KhronosGroup/Vulkan-Loader.git
- https://github.com/numactl/numactl.git
- https://code.videolan.org/videolan/x264.git
- https://bitbucket.org/multicoreware/x265_git.git
- https://github.com/sekrit-twc/zimg.git
- https://github.com/zapping-vbi/zvbi.git
- https://github.com/FFmpeg/nv-codec-headers.git
- https://github.com/GPUOpen-LibrariesAndSDKs/AMF/archive/refs/tags/v1.4.35.tar.gz
- https://gitlab.com/AOMediaCodec/SVT-AV1.git
- https://github.com/Oblomov/clinfo.git
- https://salsa.debian.org/xorg-team/vulkan/vulkan-tools.git
  - https://salsa.debian.org/xorg-team/vulkan/vulkan-loader.git
  - https://salsa.debian.org/xorg-team/vulkan/vulkan-volk.git
- https://github.com/jellyfin/jellyfin-ffmpeg.git
- https://github.com/jellyfin/jellyfin-web.git
- https://github.com/jellyfin/jellyfin.git

NOTE: There is https://github.com/tsukumijima/libmali-rockchip.git from the packaging repository, but this repository requires downloading 1.3 GB to compile a 30 MB binary. The repository contains a lot of compiled libraries instead of source code. This violates Flatpak and Debian packaging guidelines. Therefore this repository will not be included in the manifest for now.

## Known issues

### Error: Catalogue file has no screenshots

Error message:
```
"appstream-missing-screenshots: Catalogue file has no screenshots. Please check if screenshot URLs are reachable"
```

You will get this error message when you reference screenshots in the manifest file which are not yet on the master branch.
Upload the new screenshots first and get them merged, then create a PR that includes the screenshots in the manifest.

### systemdlint

```
$ systemdlint data/systemd/*
data/systemd/flatpak-update.service:1:error [Security.NoUser] - Neither User nor DynamicUser is set
data/systemd/flatpak-update.timer:3:warning [ReferencedUnitNotFound] - The Unit 'flatpak-update.service' referenced was not found in filesystem
data/systemd/flatpak-update-onactive.timer:3:warning [ReferencedUnitNotFound] - The Unit 'flatpak-update.service' referenced was not found in filesystem
data/systemd/jellyfin.service:1:error [Security.NoUser] - Neither User nor DynamicUser is set 
data/systemd/jellyfin.service:13:error [InvalidValue] - SuccessExitStatus=0 143
```

- `[Security.NoUser]` = https://github.com/priv-kweihmann/systemdlint/issues/64
- `[ReferencedUnitNotFound]` = Because it is not installed on the system yet.
- `[InvalidValue] - SuccessExitStatus=0 143` = https://github.com/priv-kweihmann/systemdlint/issues/74

## Branding & Icon

* Icon source: https://github.com/jellyfin/jellyfin-ux/blob/master/branding/android/release/app_icon_foreground.svg
* Used template: https://docs.flathub.org/docs/for-app-authors/metainfo-guidelines/quality-guidelines/

## Build Instructions for v10.9

> [!WARNING]
> Obsolete since 2024-11-24, use GitHub Actions or `make`.
>
> <details>
> <summary>Details</summary>
>
> ```bash
> # Clone the repository.
> # Alternative: git submodule update --init --recursive
> git clone --recurse-submodules https://github.com/flathub/org.jellyfin.JellyfinServer
> cd "org.jellyfin.JellyfinServer"
>
> # Clone Jellyfin sources.
> tag_jellyfin="$(curl -s https://api.github.com/repos/jellyfin/jellyfin/tags | jq -r .[0].name)"
> tag_jellyfin_web="$(curl -s https://api.github.com/repos/jellyfin/jellyfin-web/tags | jq -r .[0].name)"
> [[ "${tag_jellyfin}" != "${tag_jellyfin_web}" ]] && echo "Warning version numbers don't match (${tag_jellyfin} vs ${tag_jellyfin_web})"
> git clone --depth 1 -b "${tag_jellyfin}" https://github.com/jellyfin/jellyfin.git
> git clone --depth 1 -b "${tag_jellyfin_web}" https://github.com/jellyfin/jellyfin-web.git
>
> # Fetch builder tools.
> git clone --depth 1 https://github.com/flatpak/flatpak-builder-tools.git
>
> # Install and run generator for node with pipx, recommended in the README.
> cd "flatpak-builder-tools/node/"
> pipx install .
> cd -
> flatpak-node-generator -o "npm-generated-sources.json" npm "jellyfin-web/package-lock.json"
>
> # Alternative: Install and run generator for node with poetry.
> # pipx install poetry
> # poetry install -C ./flatpak-builder-tools/node/
> # ./flatpak-builder-tools/node/.venv/bin/flatpak-node-generator \
> #   -o "npm-generated-sources.json" npm "jellyfin-web/package-lock.json"
> ```
>
> ### Build for x86_64
>
> ```bash
> # Install dependencies for x86_64.
> flatpak --user install org.freedesktop.Platform/x86_64/23.08
> flatpak --user install org.freedesktop.Sdk/x86_64/23.08
> flatpak --user install org.freedesktop.Sdk.Extension.dotnet8/x86_64/23.08
> flatpak --user install org.freedesktop.Sdk.Extension.llvm18/x86_64/23.08
> flatpak --user install org.freedesktop.Sdk.Extension.node20/x86_64/23.08
>
> # Generate sources for DotNet.
> ./flatpak-builder-tools/dotnet/flatpak-dotnet-generator.py \
>   --dotnet 8 --freedesktop 23.08 --runtime=linux-x64 \
>   "nuget-generated-sources-x64.json" "jellyfin/Jellyfin.Server/Jellyfin.Server.csproj"
>
> # Start the build process.
> flatpak-builder \
>   --user \
>   --arch x86_64 \
>   --repo "repo" \
>   --force-clean \
>   "build-dir_x86_64" \
>   "org.jellyfin.JellyfinServer.yml"
>
> # Install/test artifacts locally.
> # flatpak-builder \
> #   --user \
> #   --install \
> #   --force-clean "build-dir_x86_64" "org.jellyfin.JellyfinServer.yml"
>
> # Create a redistributable bundle.
> flatpak build-bundle \
>   "repo" \
>   --arch x86_64 \
>   "JellyfinServer-version-TESTING-$(date -I)-amd64.flatpak" \
>   "org.jellyfin.JellyfinServer"
> ```
>
> ### Build for arm64
>
> ```bash
> # Install support packages for building arm64 on x86_64.
> # NOTE:
> # * Build will be slow. Waiting about 1 hour alone on webpack.
> # * Build may take +3 hours on a fast 16 core machine with fast SSD.
> # * Package names for other distributions skipped for brevity.
> apt install -y binfmt-support qemu-user-static
> # Install dependencies for arm64.
> flatpak --user install org.freedesktop.Platform/aarch64/23.08
> flatpak --user install org.freedesktop.Sdk/aarch64/23.08
> flatpak --user install org.freedesktop.Sdk.Extension.dotnet8/aarch64/23.08
> flatpak --user install org.freedesktop.Sdk.Extension.llvm18/aarch64/23.08
> flatpak --user install org.freedesktop.Sdk.Extension.node20/aarch64/23.08
>
> # Generate sources for DotNet.
> ./flatpak-builder-tools/dotnet/flatpak-dotnet-generator.py \
>   --dotnet 8 --freedesktop 23.08 --runtime=linux-arm64 \
>   "nuget-generated-sources-arm64.json" "jellyfin/Jellyfin.Server/Jellyfin.Server.csproj"
>
> # Start the build process.
> flatpak-builder \
>   --user \
>   --arch aarch64 \
>   --repo "repo" \
>   --force-clean \
>   "build-dir_aarch64" \
>   "org.jellyfin.JellyfinServer.yml"
>
> # Create a redistributable bundle.
> flatpak build-bundle \
>   "repo" \
>   --arch aarch64 \
>   "JellyfinServer-version-TESTING-$(date -I)-arm64.flatpak" \
>   "org.jellyfin.JellyfinServer"
> ```
> </details>

## Build Instructions from the initial README.md file

> [!WARNING]
> Obsolete since 2024-11-24, use GitHub Actions or `make`.
>
> <details>
> <summary>Details</summary>
>
> Generate sources cache with GitHub Actions
>
> https://github.com/istori1/jellyfin-flatpak-cache-sources
>
> ### Generate cache localy (10.8)
>
> #### Clone flatpak tools
>
> `git clone --depth 1 https://github.com/flatpak/flatpak-builder-tools.git`
>
> #### Generate cache for NuGet
>
> `git clone --depth 1 -b v10.8.10 https://github.com/jellyfin/jellyfin.git`
>
> `./flatpak-builder-tools/dotnet/flatpak-dotnet-generator.py --runtime=linux-x64 nuget-generated-sources-x64.json jellyfin/Jellyfin.Server/Jellyfin.Server.csproj`
>
> `./flatpak-builder-tools/dotnet/flatpak-dotnet-generator.py --runtime=linux-arm64 nuget-generated-sources-arm64.json jellyfin/Jellyfin.Server/Jellyfin.Server.csproj`
>
> #### Generate cache for npm
>
> `git clone --depth 1 -b v10.8.10 https://github.com/jellyfin/jellyfin-web.git`
>
> `pip install ./flatpak-builder-tools/node`
>
> `.local/bin/flatpak-node-generator -o npm-generated-sources.json npm jellyfin-web/package-lock.json`
>
> #### Remove source clones
>
> `rm -rf {jellyfin,jellyfin-web,flatpak-builder-tools}`
> </details>