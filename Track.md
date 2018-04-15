**Endpoint: "/track"**

## GET ##

##### Summary #####
Gets all track for an artist or album

##### Parameters ######

Required:

`artistId (int)` or `albumId (int)`

##### Returns JsonArray ######

```JSON
[
  {
    "artistId": 495,
    "trackFileId": 0,
    "albumId": 6126,
    "explicit": false,
    "absoluteTrackNumber": 1,
    "trackNumber": "1",
    "title": "Radioactive",
    "duration": 186813,
    "mediumNumber": 1,
    "hasFile": false,
    "monitored": true,
    "id": 77644
  },
  {
    "artistId": 495,
    "trackFileId": 0,
    "albumId": 6126,
    "explicit": false,
    "absoluteTrackNumber": 10,
    "trackNumber": "10",
    "title": "Underdog",
    "duration": 209440,
    "mediumNumber": 1,
    "hasFile": false,
    "monitored": true,
    "id": 77645
  }
]
```