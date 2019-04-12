**Endpoint: "/album"**

## GET ##

##### Summary #####
Gets information about Albums, passing no parameters retrieves all db albums

##### Parameters ######

Required:
*None*

Optional:

`albumIds (list int)` - Retrieve info for all albums in list

`artistId (int)` - Retrieve all DB albums for a given artist Id

`foreignAlbumId (int)` - Retrieve info for album with given foreignId

`includeAllArtistAlbums (bool)` - Include all artist albums in response (Used of UI)



##### Returns JsonArray ######

```JSON
[
    {
        "title": "One Hot Minute",
        "disambiguation": "",
        "overview": "One Hot Minute is the sixth studio album by American rock band Red Hot Chili Peppers, released on September 12, 1995 by Warner Bros. Records. The worldwide success of the band's previous album Blood Sugar Sex Magik (1991) caused guitarist John Frusciante to become uncomfortable with their status, eventually quitting mid-tour in 1992. Vocalist Anthony Kiedis, who had resumed addictions to cocaine and heroin in 1994 after being sober for more than five years, approached his lyricism with a reflective outlook on drugs and their harsh effects.  It is the only studio album to feature Dave Navarro as the band's lead guitarist, who had joined the band in 1993 after a series of short-term replacements for Frusciante.  Drummer Chad Smith and founding bassist Flea round out the main band personnel.  The album was produced by Rick Rubin, who also produced their prior album.\nOne Hot Minute was a commercial disappointment, despite producing three hit singles and reaching number four on the US Billboard 200. Although it sold over two million copies and was certified multi platinum, it nonetheless sold fewer than half as many copies as Blood Sugar Sex Magik and received much less critical acclaim. Navarro was ultimately fired from the band in 1998 due to creative differences.",
        "artistId": 3,
        "foreignAlbumId": "0228aef5-0a09-369a-b848-349567572fa5",
        "monitored": true,
        "anyReleaseOk": true,
        "profileId": 1,
        "duration": 4722408,
        "albumType": "Album",
        "secondaryTypes": [],
        "mediumCount": 1,
        "ratings": {
            "votes": 11,
            "value": 7.3
        },
        "releaseDate": "1995-09-08T00:00:00Z",
        "releases": [
            {
                "id": 1,
                "albumId": 1,
                "foreignReleaseId": "56e5d947-4559-4b70-b8e8-48433c318057",
                "title": "One Hot Minute",
                "status": "Official",
                "duration": 3978622,
                "trackCount": 14,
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
                    "Japan"
                ],
                "label": [
                    "Warner Bros. Records"
                ],
                "format": "CD",
                "monitored": false
            },
            {
                "id": 2,
                "albumId": 1,
                "foreignReleaseId": "5627e18a-9700-4d13-9630-d6df0c01ec16",
                "title": "One Hot Minute",
                "status": "Official",
                "duration": 3673825,
                "trackCount": 13,
                "media": [
                    {
                        "mediumNumber": 1,
                        "mediumName": "",
                        "mediumFormat": "Digital Media"
                    }
                ],
                "mediumCount": 1,
                "disambiguation": "24bit/96kHz",
                "country": [
                    "Japan"
                ],
                "label": [
                    "Warner Bros. Records"
                ],
                "format": "Digital Media",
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
            "lastInfoSync": "2019-04-10T02:17:02.811702Z",
            "artistName": "Red Hot Chili Peppers",
            "foreignArtistId": "8bfac288-ccc5-448d-9573-c33ea2aa5c30",
            "tadbId": 0,
            "discogsId": 0,
            "overview": "Red Hot Chili Peppers are an American rock band formed in Los Angeles in 1983. The group's musical style primarily consists of rock with an emphasis on funk, as well as elements from other genres such as punk rock and psychedelic rock. When played live, their music incorporates elements of jam band due to the improvised nature of many of their performances. Currently, the band consists of founding members vocalist Anthony Kiedis and bassist Flea (Michael Peter Balzary), longtime drummer Chad Smith, and former touring guitarist Josh Klinghoffer. Red Hot Chili Peppers are one of the best-selling bands of all time with over 80 million records sold worldwide, they have been nominated for 16 Grammy Awards, of which they have won six, and are the most successful band in alternative rock radio history, currently holding the records for most number-one singles (13), most cumulative weeks at number one (85) and most top-ten songs (25) on the Billboard Alternative Songs chart. In 2012, they were inducted into the Rock and Roll Hall of Fame.\nThe band's original lineup, originally named Tony Flow and the Miraculously Majestic Masters of Mayhem, featured guitarist Hillel Slovak and drummer Jack Irons, alongside Kiedis and Flea. Because of commitments to other bands, Slovak and Irons did not play on the band's self-titled debut album (1984). Slovak performed on the second and third albums, Freaky Styley (1985) and The Uplift Mofo Party Plan (1987), but he died from a heroin overdose in 1988. As a result of his friend's death, Irons chose to leave the group. After short-lived replacements on guitar and drums, John Frusciante and Chad Smith joined in 1988. The lineup of Flea, Kiedis, Frusciante, and Smith was the longest-lasting and recorded five studio albums beginning with Mother's Milk (1989). In 1990, the group signed with Warner Bros. Records and recorded the album Blood Sugar Sex Magik (1991) under producer Rick Rubin. This album became the band's first major commercial success, but Frusciante grew uncomfortable with the band's popularity and left abruptly in 1992 in the middle of the Blood Sugar Sex Magik Tour.\nAfter two temporary guitarists, Dave Navarro joined the group in 1993 and played on their subsequent album, One Hot Minute (1995). Although commercially successful, the album failed to match the critical or popular acclaim of Blood Sugar Sex Magik, selling less than half as much as its predecessor. Navarro was fired from the band in 1998. Frusciante, fresh out of drug rehabilitation, rejoined the band that same year at Flea's request. The reunited quartet returned to the studio to record Californication (1999), which became the band's biggest commercial success with 16 million copies sold worldwide. That album was followed three years later by By the Way (2002), and then four years later by the double album Stadium Arcadium (2006), their first number-one album in America. After a world tour, the group went on an extended hiatus. Frusciante announced he was amicably leaving the band in 2009 to focus on his solo career. Klinghoffer, who had worked both as a sideman for the band on their Stadium Arcadium tour and on Frusciante's solo projects, replaced him. The band's tenth studio album, I'm with You, was released in 2011 and topped the charts in 18 different countries. The band released their eleventh studio album, The Getaway, in 2016. The album was produced by Danger Mouse, marking the first time since Mother's Milk that the Red Hot Chili Peppers had not worked with Rubin, and topped the charts in ten different countries. As of November 2018, the band is in the process of working on their twelfth studio album which they expect to release in 2019.",
            "artistType": "Group",
            "disambiguation": "",
            "links": [
                {
                    "url": "http://redhotchilipeppers.com/",
                    "name": "redhotchilipeppers"
                },
                {
                    "url": "http://musicmoz.org/Bands_and_Artists/R/Red_Hot_Chili_Peppers/",
                    "name": "musicmoz"
                },
                {
                    "url": "https://www.discogs.com/artist/92476",
                    "name": "discogs"
                },
                {
                    "url": "http://www.rhcp-online.de/",
                    "name": "rhcp-online"
                },
                {
                    "url": "http://www.redhotchilipeppers.de/",
                    "name": "redhotchilipeppers"
                },
                {
                    "url": "http://theside.free.fr/bootography/offList.php3",
                    "name": "free"
                },
                {
                    "url": "https://myspace.com/redhotchilipeppers",
                    "name": "myspace"
                },
                {
                    "url": "http://www.purevolume.com/redhotchilipeppers",
                    "name": "purevolume"
                },
                {
                    "url": "https://www.imdb.com/name/nm1553090/",
                    "name": "imdb"
                },
                {
                    "url": "https://www.bbc.co.uk/music/artists/8bfac288-ccc5-448d-9573-c33ea2aa5c30",
                    "name": "bbc"
                },
                {
                    "url": "https://www.youtube.com/user/RHCPtv",
                    "name": "youtube"
                },
                {
                    "url": "https://twitter.com/chilipeppers",
                    "name": "twitter"
                },
                {
                    "url": "https://www.facebook.com/ChiliPeppers",
                    "name": "facebook"
                },
                {
                    "url": "https://www.allmusic.com/artist/mn0000883318",
                    "name": "allmusic"
                },
                {
                    "url": "https://www.last.fm/music/Red+Hot+Chili+Peppers",
                    "name": "last"
                },
                {
                    "url": "http://rateyourmusic.com/artist/red_hot_chili_peppers",
                    "name": "rateyourmusic"
                },
                {
                    "url": "https://www.wikidata.org/wiki/Q10708",
                    "name": "wikidata"
                },
                {
                    "url": "http://www.secondhandsongs.com/artist/294",
                    "name": "secondhandsongs"
                },
                {
                    "url": "http://lyrics.wikia.com/Red_Hot_Chili_Peppers",
                    "name": "wikia"
                },
                {
                    "url": "http://viaf.org/viaf/135011681",
                    "name": "viaf"
                },
                {
                    "url": "https://commons.wikimedia.org/wiki/File:Rhcp-live-pinkpop05.jpg",
                    "name": "wikimedia"
                },
                {
                    "url": "https://plus.google.com/+RedHotChiliPeppers/posts",
                    "name": "google"
                },
                {
                    "url": "http://muzikum.eu/en/122-3913/red-hot-chili-peppers/lyrics.html",
                    "name": "muzikum"
                }
            ],
            "images": [
                {
                    "coverType": "fanart",
                    "url": "http://assets.fanart.tv/fanart/music/8bfac288-ccc5-448d-9573-c33ea2aa5c30/artistbackground/red-hot-chili-peppers-4de425f4223d8.jpg"
                },
                {
                    "coverType": "logo",
                    "url": "http://assets.fanart.tv/fanart/music/8bfac288-ccc5-448d-9573-c33ea2aa5c30/hdmusiclogo/red-hot-chili-peppers-5040ea2da2e89.png"
                },
                {
                    "coverType": "banner",
                    "url": "http://assets.fanart.tv/fanart/music/8bfac288-ccc5-448d-9573-c33ea2aa5c30/musicbanner/red-hot-chili-peppers-5117ab30207cd.jpg"
                },
                {
                    "coverType": "poster",
                    "url": "http://assets.fanart.tv/fanart/music/8bfac288-ccc5-448d-9573-c33ea2aa5c30/artistthumb/red-hot-chili-peppers-4fd65a02dc177.jpg"
                }
            ],
            "path": "/music/Red Hot Chili Peppers",
            "qualityProfileId": 1,
            "languageProfileId": 1,
            "metadataProfileId": 1,
            "albumFolder": true,
            "monitored": true,
            "genres": [],
            "cleanName": "redhotchilipeppers",
            "sortName": "red hot chili peppers",
            "tags": [],
            "added": "2018-12-16T04:51:50.56632Z",
            "ratings": {
                "votes": 15,
                "value": 8.9
            },
            "statistics": {
                "albumCount": 0,
                "trackFileCount": 0,
                "trackCount": 0,
                "totalTrackCount": 0,
                "sizeOnDisk": 0,
                "percentOfTracks": 0
            },
            "id": 3
        },
        "images": [
            {
                "coverType": "disc",
                "url": "http://assets.fanart.tv/fanart/music/8bfac288-ccc5-448d-9573-c33ea2aa5c30/cdart/one-hot-minute-4f75ec6aa90b6.png"
            },
            {
                "coverType": "cover",
                "url": "http://assets.fanart.tv/fanart/music/8bfac288-ccc5-448d-9573-c33ea2aa5c30/albumcover/one-hot-minute-51f7e56356385.jpg"
            }
        ],
        "links": [
            {
                "url": "https://en.wikipedia.org/wiki/One_Hot_Minute",
                "name": "wikipedia"
            },
            {
                "url": "https://www.discogs.com/master/42539",
                "name": "discogs"
            },
            {
                "url": "http://www.allmusic.com/album/mw0000176274",
                "name": "allmusic"
            },
            {
                "url": "https://www.wikidata.org/wiki/Q117225",
                "name": "wikidata"
            }
        ],
        "statistics": {
            "trackFileCount": 0,
            "trackCount": 16,
            "totalTrackCount": 16,
            "sizeOnDisk": 0,
            "percentOfTracks": 0
        },
        "id": 1
    }
]
```