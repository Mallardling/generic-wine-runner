# Mallardling Wine Containerfiles

Whole premise of this repository is to provide various configurations for running Windows-only game servers under Wine in a containerized environment. No images are provided as they're pretty bulky and GitHub would probably have thrown me out by now. They all follow the same philosophy as my other projects do where it's ran on rootless Podman on the host and with a rootless user inside the container. Worked fine in my use-case but YMMV.

No SteamCMD included. Maybe eventually when I stop being a lazy ass I'll make an image with SteamCMD pre-installed so you can instantly set up a game server but that's more if somebody would want that, too lazy to do that otherwise.

## Types

`Generic.Containerfile` & `Generic-Cache.Containerfile` is used for building a generic Wine image that will load any executable binary from `/srv/app`. You just set `EXECUTABLE` environment variable to the `.exe` and pass extra `ARGS` if you wish also via environment variable of the same name and run the image.

```.container
# Example Quadlet for Portal Knights server
[Unit]
Description=Portal Knights Game Server

[Install]
WantedBy=default.target

[Service]
Restart=on-failure
MemoryDenyWriteExecute=false

[Container]
Image=mallardling/wine-generic:latest
ContainerName=portal-knights
Timezone=Europe/Warsaw
Environment=EXECUTABLE=pk_dedicated_server.exe
Environment=ARGS=
Volume=/srv/portalknights:/srv/app:U,Z
AutoUpdate=registry
NoNewPrivileges=true
Network=host
UserNS=auto:size=1101
```

`RobloxFreedomDistribution.Containerfile` is customized variant of `Generic.Containerfile` that changes Entrypoint to `rfd`, sets `Volume` mount on `/srv/app` and drops rfd binary in `/srv/app`. This is for running 'Roblox Freedom Distribution' project. Mount your own configuration file in any directory you want ex. `/app/GameConfig.toml` and your maps in ex. `/app`

```container
# Example Quadlet for Roblox Freedom Distribution
[Unit]
Description=Roblox Freedom Distribution

[Install]
WantedBy=default.target

[Service]
Restart=on-failure
MemoryDenyWriteExecute=false

[Container]
Image=mallardling/wine-rfd:latest
ContainerName=roblox-freedom-distribution
ServiceName=rfd
# ipv4+ipv6 fails with socket already in use error, use one or the other.
Exec=server --config_path /app/GameConfig.toml --no_colour -wp 2005 -rp 2005 --ipv4_only
Timezone=Europe/Warsaw
EnvironmentFile=%h/Environments/RFD/.env
Volume=RFDPersist:/srv/app:U,Z
Volume=%h/Configs/RFD/GameConfig.toml:/app/GameConfig.toml:ro,Z
Volume=%h/Userdata/RFD:/app:U,Z
NoNewPrivileges=true
Network=rfd.network
PublishPort=127.0.0.1:2005:2005/tcp
PublishPort=127.0.0.1:2005:2005/udp
UserNS=auto:size=11001
```

## Building

1. Clone whole repository -- `git clone https://github.com/mallardling/generic-wine-runner.git`
2. Build whatever you want -- `podman build -f Containerfile -t localhost/winerunner:latest`
3. Use the resulting image however you want

Final size for the image after building will be `3.87GB`. You'll need `~6-7GB` to build this image.

## What does it do?

- Runs as shell-less `wine-runner` (`11000:11000`) user
- Uses `null` display driver which satisfies most CLI-only Windows application cravings for a display
- Gracefully stops processes inside with `wineserer -k2` (probably)
- Makes use of `tini` to handle `SIGTERM` and `SIGINT` (also reaps sub-processes)
- Launches any mounted executable from `/srv/app`
- Near instant launch of your executable with wine (no abstractions or delays here)

## Acknowledgments

[winetricks](https://github.com/Winetricks/winetricks) is used extensively here. It configures users Wine prefix with following values: `alldlls=builtin nocrashdialog sound=disabled win11 vd=off autostart_winedbg=disabled`
and installs following redistributables/frameworks:  `mfc100 mfc110 mfc120 mfc140 mfc90 mfc80 mfc71 mfc70 mfc42 mfc40 msvcirt msvcrt40 vcrun202`. Everything is done non-interactively using well-documented parameters.

apt & dpkg is purposefully broken at the end to prevent unwanted modifications from happening while container is running. If you want an image that can always be modified and used as a base anywhere then remove `&& rm -rf /var/lib/{apt,dpkg,cache,log}/ \` from either Containerfile.

Latest stable version of Wine is obtained from [WineHQ](https://www.winehq.org/) so it's not pulled from Debian repositories.

