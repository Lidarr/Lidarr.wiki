Indexer seed ratio/time allows you to set a target seed ratio or time when the torrent is sent to the client, to allow finer control of when a torrent gets removed. 

## Compatibility
Lidarr is only able to set the seed ratio/time on clients that support setting this value via their API when the torrent is added. See the table below for client compatibility.

| Client            | Ratio      | Time       |
| ----------------- | :--------: | :--------: |
| Deluge            | Yes        | -          |
| Hadouken          | -          | -          |
| qBittorrent       | -          | -          |
| rTorrent          | -          | -          |
| Torrent Blackhole | -          | -          |
| Download Station  | -          | -          |
| Transmission      | Yes        | Idle Limit |
| uTorrent          | Yes        | Yes        |
| Vuze              | Yes        | Yes        |