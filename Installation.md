# Windows
1. Download the latest version of Lidarr from [https://lidarr.audio](https://lidarr.audio "https://lidarr.audio")
* Extract the zip file into your target directory. Use a folder that Lidarr process would have write access to (**DO NOT** use `C:\Program Files` or `C:\Program Files (x86)`)
* Run `Lidarr.exe` once as administrator to register the port and URL with Windows (Required for remote access)<sup>1</sup>
* Manually start Lidarr by running `Lidarr.exe` or `ServiceInstall.exe` to install Lidarr as a Windows service.
* Open [http://localhost:8686](http://localhost:8686) in your browser


<sup>1</sup> The port will be opened on the firewall (if enabled) for the private profile only, if you're connected to a domain or a public network the port will not be opened automatically, but can be done so manually.

# macOS #

### Manually ###
* Download latest version of Lidarr's OSX package from https://github.com/lidarr/Lidarr/releases
* Open the archive and drag the Lidarr icon to your Application folder.
  * **Note:** _In macOS 10.12+ Gatekeeper App Translocation will prevent Lidarr run directly from the Downloads folder from updating_
* Open Lidarr.app
* You should now be able to access Lidarr at [http://localhost:8686](http://localhost:8686)

# Docker #
#### Docker is available on Linux, macOS and Windows ####

Full instructions: https://github.com/lidarr/Lidarr/wiki/Docker

Running Lidarr in a Docker container eases setup and reduces package installation on the host OS. Docker is available on many platforms see the [Docker overview page](https://docs.docker.com/engine/docker-overview/) and install Docker before setting up a Lidarr under Docker. Once Docker is installed you'll need to pull the image with `docker pull linuxserver/lidarr ` and then create the container. See https://hub.docker.com/r/linuxserver/lidarr/ for the options available when creating the image.

# Linux #

_Mono 4.80 or later is required._

1. Download latest version and unpack to eg: `/opt`
2. Create Lidarr user and group, eg:
``` bash
useradd -s /bin/false -d /var/lib/lidarr/ -r -m -U lidarr
```
3. Change owner and permissions for lidarr application files:
``` bash
chown -R lidarr:lidarr   /opt/Lidarr
chmod -R a=,a+X,u+rw,g+r /opt/Lidarr
```
4. Run lidarr as system service: [Autostart on Linux](https://github.com/lidarr/Lidarr/wiki/Autostart-on-Linux)
5. Lidarr should be available on port 8686, for example: http://localhost:8686

### Ubuntu / Automated PlexGuide Installer ###

NOTE: PlexGuide Installs Docker on your Machine

1. Install PlexGuide from [https://plexguide.com](https://plexguide.com) - [GITHUB](https://github.com/Admin9705/PlexGuide.com-The-Awesome-Plex-Server) on a Clean UB16/UB18 machine
2. Select "Program Suite Installer"
3. Type lidarr
4. Lidarr will install in under 15 seconds
5. Follow screen instructions on how to access (example lidarr - lidarr.domain.com, ipv4:8686, domain:8686)

![](https://plexguide.com/news/wp-content/uploads/2018/08/Snip20180824_90.png)