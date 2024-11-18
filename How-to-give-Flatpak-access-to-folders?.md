# How to give Flatpak access to folders?

Flatpak apps are sand-boxed and containerized apps with minimal permissions.
If you want to access any other folders beyond the pre-configured ones, you need to configure permissions for the respective Flatpak.

## GUI

The easiest way do do this is with GUI [Flatseal](https://flathub.org/apps/com.github.tchx84.Flatseal):
![Screenshot from 2024-11-17 17-18-53](https://github.com/user-attachments/assets/60976aa3-cb2f-4ad8-b630-ed0dc93e6f44)

## CLI

> [!WARNING]
> This is only for advanced users who understand how to use the Linux command line and how to manipulate strings with it.

> [!NOTE]
> The location of the overrides file is: `${HOME}/.local/share/flatpak/overrides/org.jellyfin.JellyfinServer`
>
> However, it is preferred to manage the file programmatically with 
> [flatpak override](https://docs.flatpak.org/en/latest/flatpak-command-reference.html#flatpak-override).

You can do this also from the command line by adding lines to the respective Flatpak overrides file.

Here is an example:
```bash
flatpak override --user --filesystem="~/my custom folder read-only folder:ro" org.jellyfin.JellyfinServer
```

Remove `:ro` if you want to give full access for example for tag editing of media files within Jellyfin.
Usually, read-only a access is sufficient.