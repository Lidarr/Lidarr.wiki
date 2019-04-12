**Endpoint: "/Album/lookup"**

## GET ##

##### Summary #####
Searches for new albums on Lidarr API

##### Parameters ######

Required:
`term` = Either the Album's Name, using `%20` to signify spaces, as in `term=Hybrid%20Theory`

Or you can use `lidarr:b5b4bb4b-8ba5-3acf-88cb-4cae2699d8da` if you know the album's MusicBrainz ID Number - as in `term=lidarr:b5b4bb4b-8ba5-3acf-88cb-4cae2699d8da`

#### Full Breakdown: ####

```
curl --request GET "localhost:8686/api/v1/Album/lookup?term=Hybrid%20Theory&apikey=YOURAPIKEY"
```
  
-- or --

```
curl --request GET "localhost:8686/api/v1/Album/lookup?term=lidarr:b5b4bb4b-8ba5-3acf-88cb-4cae2699d8da&apikey=YOURAPIKEY"
```

##### Returns Array ######

```JSON
[
    {
        "title": "Hybrid Theory",
        "disambiguation": "",
        "overview": "Hybrid Theory is the debut studio album by American rock band Linkin Park, released on October 24, 2000, through Warner Bros. Records. As of 2017, the album has been certified diamond by the RIAA for sales in the band's home country of United States, with over eleven million units, peaking at number two on the US Billboard 200, and it also has reached high positions on other charts worldwide, with 32 million copies sold, making it the best-selling debut album since Guns N' Roses' Appetite for Destruction (1987) and the best-selling rock album of the 21st century.Recorded at NRG Recordings in North Hollywood, California, and produced by Don Gilmore, the album's lyrical themes deal with problems lead vocalist Chester Bennington experienced during his adolescence, including drug abuse and the constant fighting and divorce of his parents. Hybrid Theory takes its title from the previous name of the band as well as the concept of music theory and combining different styles.\nFour singles were released from the album: \"One Step Closer\", \"Crawling\", \"Papercut\", and \"In the End\", all of them being responsible for launching Linkin Park into mainstream popularity. While \"In the End\" was the most successful of the four, all of the singles in the album remain some of the band's most successful songs to date. Although \"Runaway\", \"Points of Authority\", and \"My December\" from the special edition bonus disc album were not released as singles, they were minor hits on alternative rock radio stations thanks to the success of all of the band's singles and the album. At the 2002 Grammy Awards, Hybrid Theory was nominated for Best Rock Album. The album is listed in the book 1001 Albums You Must Hear Before You Die. It was ranked number 11 on Billboard's 200 Albums of the Decade. A special edition of Hybrid Theory was released March 11, 2002, a year and a half after its original pressing. Linkin Park performed the album in its entirety at the Download Festival on June 14, 2014 and on August 12, 2014 it was released as a live CD titled Hybrid Theory: Live at Download Festival 2014.",
        "artistId": 2,
        "foreignAlbumId": "b5b4bb4b-8ba5-3acf-88cb-4cae2699d8da",
        "monitored": true,
        "anyReleaseOk": true,
        "profileId": 1,
        "duration": 2270000,
        "albumType": "Album",
        "secondaryTypes": [],
        "mediumCount": 1,
        "ratings": {
            "votes": 24,
            "value": 8.3
        },
        "releaseDate": "2000-05-07T00:00:00Z",
        "releases": [
            {
                "id": 218,
                "albumId": 17,
                "foreignReleaseId": "04b8953c-969a-423a-8847-ccf78b83d013",
                "title": "Hybrid Theory",
                "status": "Official",
                "duration": 2272996,
                "trackCount": 12,
                "media": [
                    {
                        "mediumNumber": 1,
                        "mediumName": "",
                        "mediumFormat": "CD"
                    }
                ],
                "mediumCount": 1,
                "disambiguation": "",
                "country": [
                    "Germany",
                    "United Kingdom"
                ],
                "label": [
                    "Warner Bros. Records"
                ],
                "format": "CD",
                "monitored": false
            }
        ],
        "genres": [],
        "media": [
            {
                "mediumNumber": 1,
                "mediumName": "",
                "mediumFormat": "Digital Media"
            }
        ],
        "artist": {
            "status": "continuing",
            "ended": false,
            "lastInfoSync": "2019-04-10T02:16:28.798362Z",
            "artistName": "Linkin Park",
            "foreignArtistId": "f59c5520-5f46-4d2c-b2c4-822eabf53419",
            "tadbId": 0,
            "discogsId": 0,
            "overview": "Linkin Park is an American rock band from Agoura Hills, California. The band's current lineup comprises vocalist/rhythm guitarist Mike Shinoda, lead guitarist Brad Delson, bassist Dave Farrell, turntablist/keyboardist Joe Hahn and drummer Rob Bourdon, all of whom are founding members. Vocalists Mark Wakefield and Chester Bennington and bassist Kyle Christner are former members of the band.\nFormed in 1996, Linkin Park rose to international fame with its debut studio album, Hybrid Theory (2000), which was certified diamond by the RIAA in 2005, and multi-platinum in several other countries. Its second album, Meteora (2003), continued the band's success, topping the Billboard 200 album chart in 2003, and was followed by extensive touring and charity work. Having adapted nu metal and rap metal to a radio-friendly yet densely layered style in its first two albums, the band explored other genres on its third album, Minutes to Midnight (2007). The album topped the Billboard charts and had the third-best debut week of any album that year.Linkin Park continued to explore a wider variation of musical types in its fourth album, A Thousand Suns (2010), layering their music with more electronic sounds. The band's fifth album, Living Things (2012), combined musical elements from all of its previous records. Its sixth album, The Hunting Party (2014), returned to a heavier rock sound, and its seventh album, One More Light (2017), was a more electronic and pop-oriented record.In 2003, MTV2 named Linkin Park the sixth-greatest band of the music video era and the third-best of the new millennium. Billboard ranked Linkin Park No. 19 on the Best Artists of the Decade chart. In 2012, the band was voted as the greatest artist of the 2000s in a Bracket Madness poll on VH1. In 2014, the band was declared as the Biggest Rock Band in the World Right Now by Kerrang!. As the best-selling band of the 21st century and one of the world's best-selling music artists overall, Linkin Park has sold more than 70 million albums worldwide and has won two Grammy Awards.Linkin Park went into an indefinite hiatus after longtime lead vocalist Bennington died from suicide by hanging on July 20, 2017. The other members of the band have yet to decide whether to continue with a new vocalist.\n\n",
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
                    "url": "https://www.imdb.com/name/nm1245493/",
                    "name": "imdb"
                },
                {
                    "url": "https://www.youtube.com/user/linkinparktv",
                    "name": "youtube"
                },
                {
                    "url": "https://www.bbc.co.uk/music/artists/f59c5520-5f46-4d2c-b2c4-822eabf53419",
                    "name": "bbc"
                },
                {
                    "url": "https://www.facebook.com/linkinPark",
                    "name": "facebook"
                },
                {
                    "url": "https://www.last.fm/music/Linkin+Park",
                    "name": "last"
                },
                {
                    "url": "https://twitter.com/linkinpark",
                    "name": "twitter"
                },
                {
                    "url": "https://www.allmusic.com/artist/mn0000289599",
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
                    "url": "https://open.spotify.com/artist/6XyY86QOPPrYVGvF9ch6wz",
                    "name": "spotify"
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
            "path": "/music/Linkin Park",
            "qualityProfileId": 1,
            "languageProfileId": 1,
            "metadataProfileId": 1,
            "albumFolder": true,
            "monitored": true,
            "genres": [],
            "cleanName": "linkinpark",
            "sortName": "linkin park",
            "tags": [],
            "added": "2018-12-16T04:51:50.56632Z",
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
                "percentOfTracks": 0
            },
            "id": 2
        },
        "images": [
            {
                "coverType": "disc",
                "url": "http://assets.fanart.tv/fanart/music/f59c5520-5f46-4d2c-b2c4-822eabf53419/cdart/hybrid-theory-4de6b93bc296a.png"
            },
            {
                "coverType": "cover",
                "url": "http://assets.fanart.tv/fanart/music/f59c5520-5f46-4d2c-b2c4-822eabf53419/albumcover/hybrid-theory-53a3dcaeb78c2.jpg"
            }
        ],
        "links": [
            {
                "url": "https://en.wikipedia.org/wiki/Hybrid_Theory",
                "name": "wikipedia"
            },
            {
                "url": "https://www.discogs.com/master/74519",
                "name": "discogs"
            },
            {
                "url": "http://musicmoz.org/Bands_and_Artists/L/Linkin_Park/Discography/Hybrid_Theory/",
                "name": "musicmoz"
            },
            {
                "url": "http://www.allmusic.com/album/mw0000102770",
                "name": "allmusic"
            },
            {
                "url": "https://www.wikidata.org/wiki/Q19862",
                "name": "wikidata"
            }
        ],
        "remoteCover": "http://assets.fanart.tv/fanart/music/f59c5520-5f46-4d2c-b2c4-822eabf53419/albumcover/hybrid-theory-53a3dcaeb78c2.jpg",
        "id": 17
    }
]
```