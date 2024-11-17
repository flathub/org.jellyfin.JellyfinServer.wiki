# How to give Flatpak access to folders?

Flatpak apps are sand-boxed and containerized apps with minimal permissions.
If you want to access any other folders beyond the pre-configured ones, you need to configure permissions for the respective Flatpak.

## GUI

The easiest way do do this is with GUI [Flatseal](https://flathub.org/apps/com.github.tchx84.Flatseal):
![Screenshot from 2024-11-17 17-18-53](https://github.com/user-attachments/assets/60976aa3-cb2f-4ad8-b630-ed0dc93e6f44)

## CLI

> [!WARNING]
> This is only for advanced users who understand the structure of override files and who know how to manipulate strings and files on the Linux command line.

You can do this also from the command line by adding lines to the respective Flatpak overrides file.

Here is an example heredoc that adds a comment:
```bash
cat >> "${HOME}/.local/share/flatpak/overrides/org.jellyfin.JellyfinServer" << EOF 
# Example content
EOF
```
