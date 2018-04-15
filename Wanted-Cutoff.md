**Endpoint: "/wanted/cutoff"**

## GET ##

##### Summary #####
Returns albums that have files on disk that do not meet the profile cutoff

##### Parameters ######

Optional:

`page (int)` - 1-indexed Default: 1

`pageSize (int)` - Default: 10

`sortKey (string)` - `releaseDate`, `albumTitle`, `artist.sortName` - Default: releaseDate

`sortDir (string)` - `asc` or `desc` - Default: asc

`includeArtist` - `true` or `false` - Default: false

`monitored` - `true` or `false` - Default: true

##### Returns JsonArray ######

```JSON
{
  "page": 1,
  "pageSize": 10,
  "sortDirection": "default",
  "totalRecords": 1,
  "records": [
    {
      "title": "Born to Run",
      "artistId": 517,
      "foreignAlbumId": "39b22944-7503-3937-8bba-09b17281cc6a",
      "monitored": true,
      "profileId": 4,
      "duration": 2368158,
      "albumType": "Album",
      "secondaryTypes": [],
      "mediumCount": 1,
      "ratings": {
        "votes": 11,
        "value": 9.1
      },
      "releaseDate": "1975-08-25T00:00:00Z",
      "currentRelease": {
        "id": "027094a4-e561-34d2-82a2-62221f4df2c7",
        "releaseDate": "2005-06-22T00:00:00Z",
        "trackCount": 8,
        "mediaCount": 1,
        "disambiguation": "",
        "country": [
          "Japan"
        ],
        "format": "CD",
        "label": [
          "Sony Records International"
        ]
      },
      "releases": [
        {
          "id": "5d4b91b9-b3ba-492d-8a54-10c6b0a8979d",
          "releaseDate": "2005-06-22T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "Remastered, Vinyl Replica",
          "country": [
            "Japan"
          ],
          "label": [
            "Sony BMG Music Entertainment"
          ],
          "format": "CD"
        },
        {
          "id": "46e5c6a9-b0a7-4e42-9162-8f412705b09d",
          "releaseDate": "1975-08-25T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "United States"
          ],
          "label": [
            "CBS"
          ],
          "format": "12\" Vinyl"
        },
        {
          "id": "d226c8cc-f58c-3b1f-997b-8243180870df",
          "releaseDate": "1994-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "United Kingdom"
          ],
          "label": [
            "Legacy"
          ],
          "format": "CD"
        },
        {
          "id": "75f8eb6f-0e11-436d-8f40-2b523b21610f",
          "releaseDate": "2001-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "made in Japan",
          "country": [
            "United States"
          ],
          "label": [
            "CBS"
          ],
          "format": "CD"
        },
        {
          "id": "301a74a9-4abd-4b3b-8aaf-26e6648cc737",
          "releaseDate": "2015-04-18T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "United States"
          ],
          "label": [
            "Columbia"
          ],
          "format": "12\" Vinyl"
        },
        {
          "id": "2cb4c40a-b70c-4713-bb5e-6f7f7055f580",
          "releaseDate": "2014-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "30th anniversary edition",
          "country": [
            "[Worldwide]"
          ],
          "label": [
            "Columbia"
          ],
          "format": "Digital Media"
        },
        {
          "id": "d3d7f77b-c4d3-4e50-932e-22090512b333",
          "releaseDate": "2001-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "30th anniversary edition",
          "country": [],
          "label": [
            "Columbia"
          ],
          "format": "CD"
        },
        {
          "id": "ba387f9a-6770-4ed7-a108-e0fa946f070f",
          "releaseDate": "1988-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "Europe"
          ],
          "label": [
            "CBS"
          ],
          "format": "CD"
        },
        {
          "id": "1d404e1d-fcb6-3a52-b478-e706e893c897",
          "releaseDate": "1975-08-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "United States"
          ],
          "label": [
            "Columbia"
          ],
          "format": "12\" Vinyl"
        },
        {
          "id": "d143caf4-66e7-445b-9831-2c11ba9b6f89",
          "releaseDate": "1975-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "United Kingdom"
          ],
          "label": [
            "CBS"
          ],
          "format": "12\" Vinyl"
        },
        {
          "id": "944b7aac-345a-4c59-9b9a-3d4c02db3130",
          "releaseDate": "2005-11-12T00:00:00Z",
          "trackCount": 38,
          "mediaCount": 3,
          "disambiguation": "",
          "country": [
            "United States"
          ],
          "label": [
            "Columbia"
          ],
          "format": "2xDVD-Video + CD"
        },
        {
          "id": "ec7acb3a-8025-4ee2-9f7a-12f51ae3971c",
          "releaseDate": "1975-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "Canada"
          ],
          "label": [
            "Columbia"
          ],
          "format": "12\" Vinyl"
        },
        {
          "id": "a9856cd2-c168-4bbe-b49e-c489e9e0a0c2",
          "releaseDate": "1995-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "United States"
          ],
          "label": [
            "Legacy",
            "Columbia"
          ],
          "format": "CD"
        },
        {
          "id": "f7e548e8-4bae-4f69-bd6e-f86935adcdd2",
          "releaseDate": "2015-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "Europe"
          ],
          "label": [
            "Columbia"
          ],
          "format": "CD"
        },
        {
          "id": "850804ac-897e-4c00-bc6b-1ea478bd80c5",
          "releaseDate": "2001-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "Europe"
          ],
          "label": [
            "CBS"
          ],
          "format": "CD"
        },
        {
          "id": "027094a4-e561-34d2-82a2-62221f4df2c7",
          "releaseDate": "2005-06-22T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "Japan"
          ],
          "label": [
            "Sony Records International"
          ],
          "format": "CD"
        },
        {
          "id": "2f762434-1566-458d-b596-88da10d73854",
          "releaseDate": "1992-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "United States"
          ],
          "label": [
            "Columbia"
          ],
          "format": "MiniDisc"
        },
        {
          "id": "55b45a84-f86d-3d00-95fd-05b1a666f8ec",
          "releaseDate": "1999-08-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "Japan"
          ],
          "label": [
            "SME Records"
          ],
          "format": "CD"
        },
        {
          "id": "6c532272-56ea-4a16-a43f-ad7e19cf1845",
          "releaseDate": "2005-11-15T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "30th anniversary edition",
          "country": [
            "[Worldwide]"
          ],
          "label": [
            "Columbia"
          ],
          "format": "Digital Media"
        },
        {
          "id": "8324ff3f-3454-423c-b07b-3fddce9ae3f4",
          "releaseDate": "2001-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "BMG Direct club version",
          "country": [
            "United States"
          ],
          "label": [
            "CBS"
          ],
          "format": "CD"
        },
        {
          "id": "96c2c341-6a63-31c4-8453-1db79f881e78",
          "releaseDate": "2003-05-05T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "United Kingdom"
          ],
          "label": [
            "Columbia"
          ],
          "format": "CD"
        },
        {
          "id": "eff59b2c-fd85-4ed5-8717-a27ddf9b551e",
          "releaseDate": "2001-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "Europe"
          ],
          "label": [
            "Columbia"
          ],
          "format": "CD"
        },
        {
          "id": "106f4a5c-36aa-4f2b-959e-1ac0a8e06c58",
          "releaseDate": "2005-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "30th anniversary edition",
          "country": [
            "Germany"
          ],
          "label": [
            "Columbia"
          ],
          "format": "CD"
        },
        {
          "id": "bf21a240-09b0-4560-8e98-96144cb60c25",
          "releaseDate": "2001-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "United States"
          ],
          "label": [
            "Columbia",
            "CBS"
          ],
          "format": "CD"
        },
        {
          "id": "58d54b37-e37d-3b53-87dd-09cc1590ed79",
          "releaseDate": "1983-08-16T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "United States"
          ],
          "label": [
            "CBS"
          ],
          "format": "CD"
        },
        {
          "id": "c1db9324-857a-4706-92bb-1f7d97c56843",
          "releaseDate": "1994-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "United States"
          ],
          "label": [
            "Columbia",
            "Legacy",
            "MasterSound"
          ],
          "format": "CD"
        },
        {
          "id": "34af0e97-b43e-433d-aa07-c669bc5af74e",
          "releaseDate": "1977-01-01T00:00:00Z",
          "trackCount": 8,
          "mediaCount": 1,
          "disambiguation": "",
          "country": [
            "United States"
          ],
          "label": [
            "Columbia"
          ],
          "format": "12\" Vinyl"
        }
      ],
      "genres": [],
      "media": [
        {
          "mediumNumber": 1,
          "mediumName": "",
          "mediumFormat": "CD"
        }
      ],
      "images": [
        {
          "coverType": "disc",
          "url": "http://assets.fanart.tv/fanart/music/70248960-cb53-4ea4-943a-edb18f7d336f/cdart/born-to-run-50b8a21395525.png"
        },
        {
          "coverType": "cover",
          "url": "http://assets.fanart.tv/fanart/music/70248960-cb53-4ea4-943a-edb18f7d336f/albumcover/born-to-run-51be3d2e87b6a.jpg"
        }
      ],
      "statistics": {
        "trackFileCount": 1,
        "trackCount": 8,
        "totalTrackCount": 8,
        "sizeOnDisk": 6604928,
        "percentOfEpisodes": 12.500
      },
      "id": 6451
    }
  ]
}
```