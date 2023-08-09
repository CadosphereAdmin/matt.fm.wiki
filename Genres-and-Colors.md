The YouTube API returns genre information provided by the original uploaders. We store that information (mostly for fun, but it helps sort the music) and have devised a cunning plan to convey that information on the website! 

This information is originally provided to Matt.FM in `Matt-FM/youtube.py/get_video_info()` and we get it from `["topicDetails"]["topicCategories"]` and we take the first link by default. These are links to Wikipedia, and while we can't confirm for sure, we use [this list](https://en.wikipedia.org/wiki/List_of_music_genres_and_styles) to see our enum. 

The following table is for all the genres currently in Matt.FM, it may not be 100% up to date but I will do my best:

| Genre | Color | Color Explination (provided by ChatGPT) |
|---|---|---|
| Art | ![#E6CCFF](https://placehold.co/10x10/e6ccff/e6ccff.png) #E6CCFF | Represents creativity, elegance, and sophistication often associated with classical and refined music. |
| Avant-Garde | ![#A3FFD9](https://placehold.co/10x10/a3ffd9/a3ffd9.png) #A3FFD9 | Evokes a sense of innovation, experimentation, and unconventional thinking. |
| Experimental |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |

![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) `#f03c15`
    Experimental music: Light Yellow (#FFFFB3) - Reflects curiosity, novelty, and the openness to explore new sounds and concepts.
    Blues: Sky Blue (#C2E2FF) - Resembles the calming and reflective nature often found in blues music.
    Country music: Light Pink (#FFD1D1) - Elicits a warm and nostalgic feel, akin to the sentimental and storytelling aspects of country music.
    Easy listening: Peach (#FFD8B1) - Offers a gentle and pleasant vibe, suitable for easy-listening melodies.
    Electronic music: Robin's Egg Blue (#A3E4E4) - Conjures an electronic, futuristic atmosphere, reminiscent of technology and modernity.
    Folk music: Mint (#C9F1A9) - Brings forth an earthy, organic, and natural connection associated with folk tunes.
    Contemporary folk music: Coral (#FFC6B3) - Combines a modern touch with traditional elements, symbolizing contemporary folk music's fusion.
    Hip hop music: Light Gray (#E0E0E0) - Provides a neutral backdrop that contrasts the genre's vibrant and dynamic culture.
    Jazz: Lavender (#D6B3FF) - Exudes the sophisticated, smooth, and often improvisational qualities of jazz music.
    Pop: Baby Pink (#FFCCCC) - Radiates a youthful, fun, and catchy essence, synonymous with popular music.
    Rhythm and blues: Periwinkle Blue (#E0E0FF) - Represents the emotional depth and soulful tones found in R&B music.
    Indie rock: Aqua (#B2E8D8) - Captures the indie genre's independent spirit, creativity, and sometimes dreamy soundscapes.
    Rock music: Light Gray (#E6E6E6) - Presents a balanced and neutral backdrop for the diverse world of rock music.
    Metal music: Light Silver (#B3B3B3) - Symbolizes the metallic, heavy sound while maintaining a lighter, aesthetic touch.
    Punk rock: Salmon (#FF9999) - Expresses the energetic, rebellious, and sometimes abrasive nature of punk rock.
    Religious music: Cream (#FFFFE0) - Conveys purity, spirituality, and reverence often associated with religious musical expressions.
    Children's music: Light Yellow (#FFFF99) - Portrays a cheerful, playful, and childlike atmosphere fitting for kids' music.