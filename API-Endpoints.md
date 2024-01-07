## API Endpoint Status
| Endpoint | Developed | Operating |
| -------- | --------- | --------- |
| `/song/full` | no | no |
| `/song/minimal` | no | no |
| `/playlist/today` | yes | no |
| `/playlist/counts` | no | no |
| `/playlist/search` | no | no |

## Full Song Response (POST)
<u>**Description:**</u> This endpoints allows you to get all data that we have on one or more songs. This endpoint will take in a JSON formatted list of Matt.FM IDs and return a JSON formatted array containing all of the information for those songs. 

<u>**Endpoint:**</u> `/song/full`

<u>**BODY:**</u>

```json
{['mfm_ID 1', 'mfm_ID2', ...]}
```

<u>**Response:**</u>

```json
[
    {
        "mattfm": {
            "date": "2023-07-15T11:30:05.000Z",
            "mattfm_id": "D07965"
        },
        "reddit": {
            "subreddit": "musicaljenga",
            "title": "All I Do - Stevie Wonder cover",
            "downvotes": 0,
            "upvotes": 88,
            "author": "BigDBee007",
            "permalink": "/r/musicaljenga/comments/14zxcrj/all_i_do_stevie_wonder_cover/",
            "date_posted": "2023-07-15T00:45:05.000Z"
        },
        "youtube": {
            "yt_id": "hKjoURaktGw",
            "published": "2022-11-16T10:56:53Z",
            "channelId": "UC1Vlra7XzStBBVkcBXkAo4g",
            "title": "Pigs Pigs Pigs Pigs Pigs Pigs Pigs – Mr Medicine (Official Video)",
            "description": "Pigs Pigs Pigs Pigs Pigs Pigs Pigs – Mr Medicine (Official Video)\n\nTaken from the album 'Land Of Sleeper' (Launch293) released 17 February 2023\n\nOrder LP and CD, buy merch and up-and-coming gig tickets here: \nhttps://pigsx7.ffm.to/landofsleeper\n\nVideo credits:\nWilm Danby: Concept, Producer, Director, Cameras, Post Production, Editing\nJodie Lowe: Make Up\nSara Evelyn: Costume making and production assistant\nThanks to Julian Ive and The Cluny\n\nArtist: Pigs Pigs Pigs Pigs Pigs Pigs Pigs\nTrack: Mr Medicine\nPublished: 1 November 2022\nCat No: Launch294\nCopyright: Rocket Recordings 2022\n\n---",
            "thumbnail": "https://i.ytimg.com/vi/hKjoURaktGw/sddefault.jpg",
            "artist": "Rocket Recordings",
            "duration": "170",
            "initViews": 79589,
            "finalViews": 83465,
            "genre": "https://en.wikipedia.org/wiki/Rock_music"
        }
    }
]
```

<u>**Response explanation:**</u>

* `mattfm`
    * | Variable | Datatype | Description |
      | -------- | -------- | ----------- |
      | `date` | `date` | The date that the song was initially added to the Matt.FM playlist |
      | `mattfm_id` | `string` | The unique playlist ID for the song, it is a MD5 hash made by generating a hash of the string `[youtube][yt_id]+[reddit][permalink]` |
* `reddit`
    * | Variable | Datatype | Description |
      | -------- | -------- | ----------- |
      | `subreddit` | `string` | The subreddit the song was posted to |
      | `title` | `string` | The title of the reddit post |
      | `downvotes` | `double` (`bigint` in PSQL) | The amount of downvotes the post has received |
      | `upvotes`| `double` (`bigint` in PSQL) | The amount of upvotes the post has received |
      | `author` | `string` | The original poster of the post |
      | `permalink` | `string` | A permanent link to the original post |
      | `dateposted` | `date` | The date the the post was created |
* `youtube`
    * | Variable | Datatype | Description |
      | -------- | -------- | ----------- |
      | `yt_id` | `string` | The unique ID for the youtube video |
      | `published` | `date` | The date the post was created |
      | `channelId` | `string` | The ID to link to the channel directly |
      | `title` | `string` | The full title of the video |
      | `description` | `string` | The full raw description for the video |
      | `thumbnail` | `string` | The URL source for the standard resolution thumbnail |
      | `artist` | `string` | The human-readable channel name |
      | `duration` | `int` | The length of the video in full seconds |
      | `initViews` | `int` | The number of views the video had when it was added to the playlist |
      | `finalViews` | `int` | The number of views the video had when it was removed from the playlist |
      | `genre` | `string` | The URL for the Wikipedia page of the song genre |

## Minimal Song Response (POST)
<u>**Description:**</u> This is similar to the full song response, but it is a lot less information and a bit easier on the server.

<u>**Endpoint:**</u> `/song/minimal/`

<u>**BODY:**</u>

```json
['mfm_ID 1', 'mfm_ID2', ...]
```

<u>**Response:**</u>

```json
[
    {
        "mattfm": {
            "date": "2023-07-15T11:30:05.000Z",
            "mattfm_id": "D07965"
        },
        "reddit": {
            "title": "All I Do - Stevie Wonder cover",
            "permalink": "/r/musicaljenga/comments/14zxcrj/all_i_do_stevie_wonder_cover/",
        },
        "youtube": {
            "yt_id": "hKjoURaktGw",
            "channelId": "UC1Vlra7XzStBBVkcBXkAo4g",
            "title": "Pigs Pigs Pigs Pigs Pigs Pigs Pigs – Mr Medicine (Official Video)",
            "description": "Pigs Pigs Pigs Pigs Pigs Pigs Pigs – Mr Medicine (Official Video)\n\nTaken from the album 'Land Of Sleeper' (Launch293) released 17 February 2023\n\nOrder LP and CD, buy merch and up-and-coming gig tickets here: \nhttps://pigsx7.ffm.to/landofsleeper\n\nVideo credits:\nWilm Danby: Concept, Producer, Director, Cameras, Post Production, Editing\nJodie Lowe: Make Up\nSara Evelyn: Costume making and production assistant\nThanks to Julian Ive and The Cluny\n\nArtist: Pigs Pigs Pigs Pigs Pigs Pigs Pigs\nTrack: Mr Medicine\nPublished: 1 November 2022\nCat No: Launch294\nCopyright: Rocket Recordings 2022\n\n---",
            "thumbnail": "https://i.ytimg.com/vi/hKjoURaktGw/sddefault.jpg",
            "artist": "Rocket Recordings",
            "duration": "170",
            "initViews": "79589",
            "genre": "https://en.wikipedia.org/wiki/Rock_music"
        }
    }
]
```

<u>**Response Explanation:**</u>

* `mattfm`
    * | Variable | Datatype | Description |
      | -------- | -------- | ----------- |
      | `date` | `date` | The date that the song was initially added to the Matt.FM playlist |
      | `mattfm_id` | `string` | The unique playlist ID for the song, it is a MD5 hash made by generating a hash of the string `[youtube][yt_id]+[reddit][permalink]` |
* `reddit`
    * | Variable | Datatype | Description |
      | -------- | -------- | ----------- |
      | `title` | `string` | The title of the reddit post |
      | `permalink` | `string` | A permanent link to the original post |
* `youtube`
    * | Variable | Datatype | Description |
      | -------- | -------- | ----------- |
      | `yt_id` | `string` | The unique ID for the youtube video |
      | `channelId` | `string` | The ID to link to the channel directly |
      | `title` | `string` | The full title of the video |
      | `description` | `string` | The full raw description for the video |
      | `thumbnail` | `string` | The URL source for the standard resolution thumbnail |
      | `artist` | `string` | The human-readable channel name |
      | `duration` | `int` | The length of the video in full seconds |
      | `initViews` | `int` | The number of views the video had when it was added to the playlist |
      | `genre` | `string` | The URL for the Wikipedia page of the song genre |

## Today's Songs (GET)
<u>**Description:**</u> Returns the minimal data response for the songs on today's playlist.

<u>**Endpoint:**</u> `/playlist/today`

<u>**Response:**</u>

```json
[
    {
        "mattfm": {
            "date": "2023-07-15T11:30:05.000Z",
            "mattfm_id": "D07965"
        },
        "reddit": {
            "title": "All I Do - Stevie Wonder cover",
            "permalink": "/r/musicaljenga/comments/14zxcrj/all_i_do_stevie_wonder_cover/",
        },
        "youtube": {
            "yt_id": "hKjoURaktGw",
            "channelId": "UC1Vlra7XzStBBVkcBXkAo4g",
            "title": "Pigs Pigs Pigs Pigs Pigs Pigs Pigs – Mr Medicine (Official Video)",
            "description": "Pigs Pigs Pigs Pigs Pigs Pigs Pigs – Mr Medicine (Official Video)\n\nTaken from the album 'Land Of Sleeper' (Launch293) released 17 February 2023\n\nOrder LP and CD, buy merch and up-and-coming gig tickets here: \nhttps://pigsx7.ffm.to/landofsleeper\n\nVideo credits:\nWilm Danby: Concept, Producer, Director, Cameras, Post Production, Editing\nJodie Lowe: Make Up\nSara Evelyn: Costume making and production assistant\nThanks to Julian Ive and The Cluny\n\nArtist: Pigs Pigs Pigs Pigs Pigs Pigs Pigs\nTrack: Mr Medicine\nPublished: 1 November 2022\nCat No: Launch294\nCopyright: Rocket Recordings 2022\n\n---",
            "thumbnail": "https://i.ytimg.com/vi/hKjoURaktGw/sddefault.jpg",
            "artist": "Rocket Recordings",
            "duration": "170",
            "initViews": "79589",
            "genre": "https://en.wikipedia.org/wiki/Rock_music"
        }
    }
]
```

<u>**Response Explanation:**</u>

* `mattfm`
    * | Variable | Datatype | Description |
      | -------- | -------- | ----------- |
      | `date` | `date` | The date that the song was initially added to the Matt.FM playlist |
      | `mattfm_id` | `string` | The unique playlist ID for the song, it is a MD5 hash made by generating a hash of the string `[youtube][yt_id]+[reddit][permalink]` |
* `reddit`
    * | Variable | Datatype | Description |
      | -------- | -------- | ----------- |
      | `title` | `string` | The title of the reddit post |
      | `permalink` | `string` | A permanent link to the original post |
* `youtube`
    * | Variable | Datatype | Description |
      | -------- | -------- | ----------- |
      | `yt_id` | `string` | The unique ID for the youtube video |
      | `channelId` | `string` | The ID to link to the channel directly |
      | `title` | `string` | The full title of the video |
      | `description` | `string` | The full raw description for the video |
      | `thumbnail` | `string` | The URL source for the standard resolution thumbnail |
      | `artist` | `string` | The human-readable channel name |
      | `duration` | `int` | The length of the video in full seconds |
      | `initViews` | `int` | The number of views the video had when it was added to the playlist |
      | `genre` | `string` | The URL for the Wikipedia page of the song genre |

## Playlist statistics (GET)
<u>**Description:**</u> Returns various statistics, interesting statistics for the playlist

<u>**Endpoint:**</u> `/playlist/stats`

<u>**Response:**</u>

```json
[
    'total_songs': 756,
    'unique_songs': 708,
    'unique_artists': 654,
    'unique_genres': 8,
]
```

<u>**Response Explanation:**</u>

| Variable | Datatype | Description |
| -------- | -------- | ----------- |
| total_songs | int | The total number of songs we've had in the playlist |
| unique_songs | int | The total number of *unique* songs |
| unique_artists | int | How many artists we've had in the playlist |
| unique_genres | int | How many different genres we have seen |

## Queried counts (POST)
<u>**Description:**</u> Counts for specific things in the database, you can ask for any column in any table and each query is treated independently 

<u>**Endpoint:**</u> `\playlist\counts`

<u>**Body:**</u>

```json
['table1.column1': "search term", 'table2.column3': "search term", ...]
```

A real world example might look something like this, and the response below is to this request

```json
['artists.name': "Toto", 'song.genre': "Electronic_music"]
```

Response:

```json
[
   {
       "artists.name": {
            "query": "Toto",
            "value": 12
       },
       "song.genre": {
            "query": "Electronic_music",
            "value": 86
       }
   }
]
```

## Search the database (POST)
<u>**Description:**</u> This allows you to search the database for something, with filters.

<u>**Endpoint:**</u> `/playlist/search`

<u>**Body:**</u>

```json
[
    {
        "query": "your search query",
        "filters": [
            "genre": "foo"
            "start_date": "2023-12-08"
            "end_date": "2023-12-12"
        ]
   }
]
```
