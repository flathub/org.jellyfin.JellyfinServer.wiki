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