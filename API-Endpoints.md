## API Endpoint Status
| Endpoint | Developed | Operating |
| -------- | --------- | --------- |
| [`/song/full`](#full-song-response-get) | $${\color{red}No}$$ | $${\color{red}No}$$ |
| [`/song/minimal`](#minimal-song-response-get)    | $${\color{red}No}$$ | $${\color{red}No}$$ |
| [`/playlist/today`](#todays-songs-get)  | $${\color{red}No}$$ | $${\color{red}No}$$ |
| [`/playlist/counts`](#playlist-statistics-get) | $${\color{red}No}$$ | $${\color{red}No}$$ |
| [`/playlist/search`](#search-the-database-get) | $${\color{red}No}$$ | $${\color{red}No}$$ |

## Full Song Response (GET)
<u>**Description:**</u> This endpoints allows you to get all data that we have on one or more songs. This endpoint will take in a comma-separated list of MattFM_IDs and return all information about the song that we have. 

<u>**Endpoint:**</u> `/song/full?mfm_id={mfm_id1},{mfm_id2}`

<u>**Response:**</u>

```json
[
    {
        "mattfm_id": "D07965A5",
        "indexed": "2024-03-10",
        "all_plays": [
            "2025-03-05",
            "2025-01-01",
            "2024-10-05"
        ],
        "song": {
            "yt_id": "dQw4w9WgXcQ",
            "published": "2009-10-25T11:30:05.000Z",
            "genre": "Pop",
            "title": "Never Gonna Give You Up",
            "description": "<p>&ldquo;Never Gonna Give You Up&rdquo; was a global smash on its release in July 1987, topping the charts in 25 countries including Rick&rsquo;s native UK and the US Billboard Hot 100. It also won the Brit Award for Best single in 1988. Stock Aitken and Waterman wrote and produced the track which was the lead-off single and lead track from Rick&rsquo;s debut LP &ldquo;Whenever You Need Somebody&rdquo;. The album was itself a UK number one and would go on to sell over 15 million copies worldwide.</p><p>The legendary video was directed by Simon West &ndash; who later went on to make Hollywood blockbusters such as Con Air, Lara Croft &ndash; Tomb Raider and The Expendables 2. The video passed the 1bn YouTube views milestone on 28 July 2021.</p><p>Subscribe to the official Rick Astley YouTube channel: https://RickAstley.lnk.to/YTSubID</p>",
            "viewcount": 83465,
            "duration": 212,
            "artist": {
                "name": "Rick Astley",
                "channel_id": "UCuAXFkgsw1L7xaCfnd5JJOw"
            },
            "thumbnail": "https://i.ytimg.com/vi/dQw4w9WgXcQ/sddefault.jpg"
        },
        "post": {
            "source": "reddit"
            "subreddit": "musicaljenga",
            "title": "Rick Astley - Never Gonna Give You Up",
            "downvotes": 0,
            "upvotes": 88,
            "author": "BigDBee007",
            "permalink": "/r/musicaljenga/comments/14zxcrj/all_i_do_stevie_wonder_cover/",
            "date_posted": "2023-07-15T00:45:05.000Z"
        }
    }
]
```

<u>**Response explanation:**</u>

* `mattfm`
    * | Variable | Datatype | Description |
      | -------- | -------- | ----------- |
      | `mattfm_id` | `string` | The unique ID we use to track songs internally. It will always be 8 characters |
      | `indexed` | `date` | The date that we first added the song to the database |
      | `all_plays` | `date[]` | An array of dates containing any date that the song was added to the playlist |
* `song`
    * | Variable | Datatype | Description |
      | -------- | -------- | ----------- |
      | `yt_id` | `string` | The unique ID for the youtube video |
      | `published` | `date` | The date the post was created |
      | `genre` | `string` | The genre of the song |
      | `title` | `string` | The title of the YouTube video |
      | `description` | `string` | The description provided by YouTube, this is an HTML string |
      | `viewcount` | `int` | The number of views on the video when it was originally indexed |  
      | `duration` | `int` | The length of the video, in number of seconds |
      | `artist.name` | `string` | The name of the YouTube channel that uploaded the video |
      | `artist.channel_id` | `string` | The unique ID of the YouTube channel | 
      | `thumbnail` | `url` | The url to the thumbnail image |    
* `post`
    * | Variable | Datatype | Description |
      | -------- | -------- | ----------- |
      | `source` | `string` | This is for future proofing, as of right not it will **always** be `reddit` |
      | `subreddit` | `string` | The subreddit that the post was made in | 
      | `title` | `string`| The title of the reddit post |
      | `downvotes` | `int` | The number of downvotes that the post had when we indexed it | 
      | `upvotes` | `int` | The number of upvotes that the post had when we indexed it | 
      | `author` | `string` | The original poster of the post |
      | `permalink` | `url` | The permalink to the original post | 
      | `date_posted` | `date` | The date the post was created on |

## Minimal Song Response (GET)
<u>**Description:**</u> This is similar to the full song response, but it is a lot less information and a bit easier on the server. Please use this one unless you specifically need more information

<u>**Endpoint:**</u> `/song/minimal/?mfm_id={mfm_id1},{mfm_id2}`

<u>**Response:**</u>

```json
[
    {
        "mattfm_id": "D07965A5",
        "indexed": "2024-03-10",
        "post": {
            "title": "All I Do - Stevie Wonder cover",
            "permalink": "/r/musicaljenga/comments/14zxcrj/all_i_do_stevie_wonder_cover/",
        },
        "song": {
            "yt_id": "dQw4w9WgXcQ",
            "title": "Never Gonna Give You Up",
            "published": "2009-10-25T11:30:05.000Z",
            "artist": "Rick Astley",
            "channel_id": "UCuAXFkgsw1L7xaCfnd5JJOw",
            "thumbnail": "https://i.ytimg.com/vi/dQw4w9WgXcQ/sddefault.jpg"
        }
    }
]
```

<u>**Response Explanation:**</u>

* `mattfm`
    * | Variable | Datatype | Description |
      | -------- | -------- | ----------- |
      | `mattfm_id` | `string` | The unique ID we use to track songs internally. It will always be 8 characters |
      | `indexed` | `date` | The date that we first added the song to the database |
* `post`
    * | Variable | Datatype | Description |
      | -------- | -------- | ----------- |
      | `title` | `string`| The title of the reddit post |
      | `permalink` | `url` | The permalink to the original post | 
* `song`
    * | Variable | Datatype | Description |
      | -------- | -------- | ----------- |
      | `yt_id` | `string` | The unique ID for the youtube video |
      | `title` | `string` | The title of the YouTube video |
      | `published` | `date` | The date the post was created |
      | `artist` | `string` | The name of the YouTube channel that uploaded the video |
      | `channel_id` | `string` | The unique ID of the YouTube channel | 
      | `thumbnail` | `url` | The url to the thumbnail image |    

## Today's Songs (GET)
<u>**Description:**</u> Returns the [minimal data](#minimal-song-response-get) response for the songs on today's playlist.

<u>**Endpoint:**</u> `/playlist/today`

<u>**Response:**</u>

```json
[
    { "minimal response": 1 },
    { "minimal response": 2 },
    ...
    { "minimal response": 100 }
]
```

## Playlist statistics (GET)
<u>**Description:**</u> Returns various, interesting statistics for the playlist

<u>**Endpoint:**</u> `/playlist/stats`

<u>**Response:**</u>

```json
[
    "total_songs": 708,
    "unique_artists": 654,
    "genres" [
        "pop": 256,
        "electronic": 119,
        "country": 45
    ],
]
```

<u>**Response Explanation:**</u>

| Variable | Datatype | Description |
| -------- | -------- | ----------- |
| `total_songs` | `int` | The total number of songs we've had in the playlist |
| `unique_artists` | `int` | How many artists we've had in the playlist |
| `unique_genres` | `int[]` | How many songs we have seen per genre |

## Search the database (GET)
<u>**Description:**</u> This allows you to search the database for something, with filters, for when you don't know a songs `mattfm_id`. Any responses from this end point will only provide you with the minimal data we have, the response will be equivalent to the [Minimal Response](#minimal-song-response-get)

<u>**Endpoint:**</u> `/playlist/search`

<u>**Potential Arguments**</u>

These arguments are all optional, but you will need to provide at least one of these. If you pass the argument with no parameters it will use the default values, unless the default value is `none` and then an input will be required. 

<u>**Generic queries:**</u> These are options that can and should be passed with every query to this endpoint.

| Argument | Datatype | Default Value | Description |
| -------- | -------- | ------------- | ----------- |
| `limit` | `int` | 25 | The maximum number of responses, in range `1-100`, you would like to get back. If there is a perfect match you may get less |
| `page` | `int` | 1 | This can be used to query more responses than what you are able to do with one response | 

<u>**Matt_FM based queries:**</u>

| Argument | Datatype | Default Value | Description |
| -------- | -------- | ------------- | ----------- |
| `mattfm_id` | `string` | `none` | Searches for a song based off the internal `mattfm_id`. This is equivalent to the [Minimal Response](#minimal-song-response-get) | 
| `start_date` | `date` | 1-week in the past | Used to search by the published date, this is the beginning of the time frame you want to search. In `YYYY-MM-DD` format | 
| `end_date` | `date` | Today | Used to search by the published date, this is the end of the time frame you want to search. In `YYYY-MM-DD` format | 

<u>**Song based queries:**</u>

| Argument | Datatype | Default Value | Description |
| -------- | -------- | ------------- | ----------- |
| `title` | `string` | `none` | Either the string title or the YouTube ID of the song you wish to find |
| `artist` | `string` | `none` | Either the string name or the YouTube ID of the artist you wish to find |
| `start_date` | `date` | 1-week in the past | Used to search by the published date, this is the beginning of the time frame you want to search. In `YYYY-MM-DD` format | 
| `end_date` | `date` | Today | Used to search by the published date, this is the end of the time frame you want to search. In `YYYY-MM-DD` format | 