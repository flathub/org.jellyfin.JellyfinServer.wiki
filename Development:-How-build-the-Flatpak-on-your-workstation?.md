# Development: How build the Flatpak on your workstation?

## Short

Use the provided `Makefile`:
```bash
make
```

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

## Known issues

### Error: Catalogue file has no screenshots

Error message:
```
"appstream-missing-screenshots: Catalogue file has no screenshots. Please check if screenshot URLs are reachable"
```

You will get this error message when you reference screenshots in the manifest file which are not yet on the master branch.
Upload the new screenshots first and get them merged, then create a PR that includes the screenshots in the manifest.

## Branding & Icon

* Icon source: https://github.com/jellyfin/jellyfin-ux/blob/master/branding/android/release/app_icon_foreground.svg
* Used template: https://docs.flathub.org/docs/for-app-authors/metainfo-guidelines/quality-guidelines/

## Build Instructions for v10.9

> [!WARNING]
> These instructions are no longer maintained and will be removed in the future when process based on the Makefile and it documentation has matured.

```bash
# Clone the repository.
# Alternative: git submodule update --init --recursive
git clone --recurse-submodules https://github.com/flathub/org.jellyfin.JellyfinServer
cd "org.jellyfin.JellyfinServer"

# Clone Jellyfin sources.
tag_jellyfin="$(curl -s https://api.github.com/repos/jellyfin/jellyfin/tags | jq -r .[0].name)"
tag_jellyfin_web="$(curl -s https://api.github.com/repos/jellyfin/jellyfin-web/tags | jq -r .[0].name)"
[[ "${tag_jellyfin}" != "${tag_jellyfin_web}" ]] && echo "Warning version numbers don't match (${tag_jellyfin} vs ${tag_jellyfin_web})"
git clone --depth 1 -b "${tag_jellyfin}" https://github.com/jellyfin/jellyfin.git
git clone --depth 1 -b "${tag_jellyfin_web}" https://github.com/jellyfin/jellyfin-web.git

# Fetch builder tools.
git clone --depth 1 https://github.com/flatpak/flatpak-builder-tools.git

# Install and run generator for node with pipx, recommended in the README.
cd "flatpak-builder-tools/node/"
pipx install .
cd -
flatpak-node-generator -o "npm-generated-sources.json" npm "jellyfin-web/package-lock.json"

# Alternative: Install and run generator for node with poetry.
# pipx install poetry
# poetry install -C ./flatpak-builder-tools/node/
# ./flatpak-builder-tools/node/.venv/bin/flatpak-node-generator \
#   -o "npm-generated-sources.json" npm "jellyfin-web/package-lock.json"
```

### Build for x86_64

```bash
# Install dependencies for x86_64.
flatpak --user install org.freedesktop.Platform/x86_64/23.08
flatpak --user install org.freedesktop.Sdk/x86_64/23.08
flatpak --user install org.freedesktop.Sdk.Extension.dotnet8/x86_64/23.08
flatpak --user install org.freedesktop.Sdk.Extension.llvm18/x86_64/23.08
flatpak --user install org.freedesktop.Sdk.Extension.node20/x86_64/23.08

# Generate sources for DotNet.
./flatpak-builder-tools/dotnet/flatpak-dotnet-generator.py \
  --dotnet 8 --freedesktop 23.08 --runtime=linux-x64 \
  "nuget-generated-sources-x64.json" "jellyfin/Jellyfin.Server/Jellyfin.Server.csproj"

# Start the build process.
flatpak-builder \
  --user \
  --arch x86_64 \
  --repo "repo" \
  --force-clean \
  "build-dir_x86_64" \
  "org.jellyfin.JellyfinServer.yml"

# Install/test artifacts locally.
# flatpak-builder \
#   --user \
#   --install \
#   --force-clean "build-dir_x86_64" "org.jellyfin.JellyfinServer.yml"

# Create a redistributable bundle.
flatpak build-bundle \
  "repo" \
  --arch x86_64 \
  "JellyfinServer-version-TESTING-$(date -I)-amd64.flatpak" \
  "org.jellyfin.JellyfinServer"
```

### Build for arm64

```bash
# Install support packages for building arm64 on x86_64.
# NOTE:
# * Build will be slow. Waiting about 1 hour alone on webpack.
# * Build may take +3 hours on a fast 16 core machine with fast SSD.
# * Package names for other distributions skipped for brevity.
apt install -y binfmt-support qemu-user-static
# Install dependencies for arm64.
flatpak --user install org.freedesktop.Platform/aarch64/23.08
flatpak --user install org.freedesktop.Sdk/aarch64/23.08
flatpak --user install org.freedesktop.Sdk.Extension.dotnet8/aarch64/23.08
flatpak --user install org.freedesktop.Sdk.Extension.llvm18/aarch64/23.08
flatpak --user install org.freedesktop.Sdk.Extension.node20/aarch64/23.08

# Generate sources for DotNet.
./flatpak-builder-tools/dotnet/flatpak-dotnet-generator.py \
  --dotnet 8 --freedesktop 23.08 --runtime=linux-arm64 \
  "nuget-generated-sources-arm64.json" "jellyfin/Jellyfin.Server/Jellyfin.Server.csproj"

# Start the build process.
flatpak-builder \
  --user \
  --arch aarch64 \
  --repo "repo" \
  --force-clean \
  "build-dir_aarch64" \
  "org.jellyfin.JellyfinServer.yml"

# Create a redistributable bundle.
flatpak build-bundle \
  "repo" \
  --arch aarch64 \
  "JellyfinServer-version-TESTING-$(date -I)-arm64.flatpak" \
  "org.jellyfin.JellyfinServer"
```

## Build Instructions from the initial README.md file

Generate sources cache with GitHub Actions

https://github.com/istori1/jellyfin-flatpak-cache-sources

### Generate cache localy (10.8)

#### Clone flatpak tools

`git clone --depth 1 https://github.com/flatpak/flatpak-builder-tools.git`

#### Generate cache for NuGet

`git clone --depth 1 -b v10.8.10 https://github.com/jellyfin/jellyfin.git`

`./flatpak-builder-tools/dotnet/flatpak-dotnet-generator.py --runtime=linux-x64 nuget-generated-sources-x64.json jellyfin/Jellyfin.Server/Jellyfin.Server.csproj`

`./flatpak-builder-tools/dotnet/flatpak-dotnet-generator.py --runtime=linux-arm64 nuget-generated-sources-arm64.json jellyfin/Jellyfin.Server/Jellyfin.Server.csproj`

#### Generate cache for npm

`git clone --depth 1 -b v10.8.10 https://github.com/jellyfin/jellyfin-web.git`

`pip install ./flatpak-builder-tools/node`

`.local/bin/flatpak-node-generator -o npm-generated-sources.json npm jellyfin-web/package-lock.json`

#### Remove source clones

`rm -rf {jellyfin,jellyfin-web,flatpak-builder-tools}`