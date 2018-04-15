**Endpoint: "/Artist/lookup"**

## GET ##

##### Summary #####
Searches for new artists on Lidarr API

##### Parameters ######

Required:
`term` = Either the Artist's Name, using `%20` to signify spaces, as in `term=Linkin%20Park`

Or you can use `lidarr:f59c5520-5f46-4d2c-b2c4-822eabf53419` if you know the program's MusicBrainz ID Number - as in `term=lidarr:f59c5520-5f46-4d2c-b2c4-822eabf53419`

#### Full Breakdown: ####

```
curl --request GET "localhost:8686/api/v1/Artist/lookup?term=Linkin%20Park&apikey=YOURAPIKEY"
```
  
-- or --

```
curl --request GET "localhost:8686/api/v1/Artist/lookup?term=lidarr:f59c5520-5f46-4d2c-b2c4-822eabf53419&apikey=YOURAPIKEY"
```

##### Returns Array ######

```JSON
[
  {
    "status": "continuing",
    "ended": false,
    "artistName": "Linkin Park",
    "foreignArtistId": "f59c5520-5f46-4d2c-b2c4-822eabf53419",
    "tadbId": 0,
    "discogsId": 0,
    "overview": "",
    "artistType": "Group",
    "disambiguation": "",
    "links": [
      {
        "url": "http://musicmoz.org/Bands_and_Artists/L/Linkin_Park/",
        "name": "musicmoz"
      },
      {
        "url": "http://www.linkinpark.com/",
        "name": "linkinpark"
      },
      {
        "url": "https://www.discogs.com/artist/40029",
        "name": "discogs"
      },
      {
        "url": "https://myspace.com/linkinpark",
        "name": "myspace"
      },
      {
        "url": "http://www.purevolume.com/linkinparkofficial",
        "name": "purevolume"
      },
      {
        "url": "http://www.imdb.com/name/nm1245493/",
        "name": "imdb"
      },
      {
        "url": "https://www.youtube.com/user/linkinparktv",
        "name": "youtube"
      },
      {
        "url": "http://www.bbc.co.uk/music/artists/f59c5520-5f46-4d2c-b2c4-822eabf53419",
        "name": "bbc"
      },
      {
        "url": "https://www.facebook.com/linkinPark",
        "name": "facebook"
      },
      {
        "url": "http://www.last.fm/music/Linkin+Park",
        "name": "last"
      },
      {
        "url": "https://twitter.com/linkinpark",
        "name": "twitter"
      },
      {
        "url": "http://www.allmusic.com/artist/mn0000289599",
        "name": "allmusic"
      },
      {
        "url": "http://viaf.org/viaf/149159156",
        "name": "viaf"
      },
      {
        "url": "https://www.wikidata.org/wiki/Q261",
        "name": "wikidata"
      },
      {
        "url": "https://commons.wikimedia.org/wiki/File:LinkinParkBerlin2010.jpg",
        "name": "wikimedia"
      },
      {
        "url": "http://muzikum.eu/en/122-3742/linkin-park/lyrics.html",
        "name": "muzikum"
      },
      {
        "url": "http://open.spotify.com/artist/6XyY86QOPPrYVGvF9ch6wz",
        "name": "spotify"
      },
      {
        "url": "https://soundcloud.com/linkin_park",
        "name": "soundcloud"
      },
      {
        "url": "http://rateyourmusic.com/artist/linkin_park",
        "name": "rateyourmusic"
      },
      {
        "url": "https://www.musik-sammler.de/artist/1288/",
        "name": "musik-sammler"
      },
      {
        "url": "https://itunes.apple.com/us/artist/id148662",
        "name": "apple"
      },
      {
        "url": "https://play.google.com/store/music/artist?id=Ac524cs4icx4xnekce4qkegkrce",
        "name": "google"
      },
      {
        "url": "http://genius.com/artists/Linkin-park",
        "name": "genius"
      },
      {
        "url": "https://www.deezer.com/artist/92",
        "name": "deezer"
      },
      {
        "url": "https://www.instagram.com/linkinpark/",
        "name": "instagram"
      },
      {
        "url": "http://linkinpark.tumblr.com/",
        "name": "tumblr"
      },
      {
        "url": "https://bandsintown.com/linkinpark",
        "name": "bandsintown"
      },
      {
        "url": "https://www.songkick.com/artists/96404-linkin-park",
        "name": "songkick"
      },
      {
        "url": "http://www.whosampled.com/Linkin-Park/",
        "name": "whosampled"
      },
      {
        "url": "https://imvdb.com/n/linkin-park",
        "name": "imvdb"
      },
      {
        "url": "http://lyrics.wikia.com/wiki/Linkin_Park",
        "name": "wikia"
      },
      {
        "url": "https://www.worldcat.org/identities/lccn-no2001005165/",
        "name": "worldcat"
      },
      {
        "url": "http://www.spirit-of-metal.com/groupe-groupe-Linkin_Park-l-en.html",
        "name": "spirit-of-metal"
      },
      {
        "url": "http://catalogue.bnf.fr/ark:/12148/cb140522494",
        "name": "bnf"
      },
      {
        "url": "https://secondhandsongs.com/artist/11821",
        "name": "secondhandsongs"
      },
      {
        "url": "http://www.setlist.fm/setlists/linkin-park-bd6bdae.html",
        "name": "setlist"
      },
      {
        "url": "http://www.45cat.com/artist/linkin-park",
        "name": "45cat"
      },
      {
        "url": "http://mvdbase.com/person.php?&id=A5545",
        "name": "mvdbase"
      },
      {
        "url": "http://d-nb.info/gnd/10081730-0",
        "name": "d-nb"
      },
      {
        "url": "http://soundtrackcollector.com/composer/9565/",
        "name": "soundtrackcollector"
      },
      {
        "url": "http://www.rolldabeats.com/artist/linkin_park",
        "name": "rolldabeats"
      },
      {
        "url": "http://linkinpedia.com/index.php?title=Main_Page",
        "name": "linkinpedia"
      },
      {
        "url": "http://www.staimusic.com/en/bands/linkin-park_2636.html",
        "name": "staimusic"
      },
      {
        "url": "http://www.animenewsnetwork.com/encyclopedia/people.php?id=65946",
        "name": "animenewsnetwork"
      }
    ],
    "images": [
      {
        "coverType": "fanart",
        "url": "http://assets.fanart.tv/fanart/music/f59c5520-5f46-4d2c-b2c4-822eabf53419/artistbackground/linkin-park-4fcd2d8e4764f.jpg"
      },
      {
        "coverType": "logo",
        "url": "http://assets.fanart.tv/fanart/music/f59c5520-5f46-4d2c-b2c4-822eabf53419/hdmusiclogo/linkin-park-5056d1df8888d.png"
      },
      {
        "coverType": "banner",
        "url": "http://assets.fanart.tv/fanart/music/f59c5520-5f46-4d2c-b2c4-822eabf53419/musicbanner/linkin-park-505c3839d53c9.jpg"
      },
      {
        "coverType": "poster",
        "url": "http://assets.fanart.tv/fanart/music/f59c5520-5f46-4d2c-b2c4-822eabf53419/artistthumb/linkin-park-4fd5c1bd895b7.jpg"
      }
    ],
    "remotePoster": "http://assets.fanart.tv/fanart/music/f59c5520-5f46-4d2c-b2c4-822eabf53419/artistthumb/linkin-park-4fd5c1bd895b7.jpg",
    "qualityProfileId": 0,
    "languageProfileId": 0,
    "metadataProfileId": 0,
    "albumFolder": false,
    "monitored": false,
    "cleanName": "linkinpark",
    "sortName": "linkin park",
    "tags": [],
    "added": "0001-01-01T00:00:00Z",
    "ratings": {
      "votes": 22,
      "value": 8.1
    },
    "statistics": {
      "albumCount": 0,
      "trackFileCount": 0,
      "trackCount": 0,
      "totalTrackCount": 0,
      "sizeOnDisk": 0,
      "percentOfTracks": 0.0
    }
  }
]
```