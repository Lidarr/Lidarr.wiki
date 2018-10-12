To get up and running with Lidarr on [Docker](https://docs.docker.com/) you can use the **unofficial** docker image provided by [LinuxServer](https://github.com/linuxserver).

https://github.com/linuxserver/docker-lidarr

```bash
docker create \
  --name=lidarr \
  -v <path to data>:/config \
  -v <path to downloads>:/downloads \
  -v <path to music>:/music \
  -e PGID=<gid> -e PUID=<uid>  \
  -p 8686:8686 \
  linuxserver/lidarr
```

## Parameters

| Parameter | Function |
| :---: | --- |
| `-p 8686` | the port(s) |
| `-v /config` | Contains your config files|
| `-v /downloads` | Path to your download folder for music |
| `-v /music` | Path to your music library |
| `-e PGID` | for GroupID, see below for explanation |
| `-e PUID` | for UserID, see below for explanation |


These parameters may be out of date if the image is updated. For more documentation that's up-to-date, see the Docker image's github README: https://github.com/linuxserver/docker-lidarr/blob/master/README.md

## docker-compose

Example `docker-compose.yml` file:

```yml
version: '2'
services:
  lidarr:
    container_name: lidarr
    image: linuxserver/docker-lidarr
    environment:
      - TZ=<timezone>
    ports:
      - "8686:8686"
    volumes:
      - ./config:/config
      - ./music:/music
      - ./downloads:/downloads
```