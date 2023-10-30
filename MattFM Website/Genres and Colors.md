The YouTube API returns genre information provided by the original uploaders. We store that information (mostly for fun, but it helps sort the music) and have devised a cunning plan to convey that information on the website! 

This information is originally provided to Matt.FM in `Matt-FM/youtube.py/get_video_info()` and we get it from `["topicDetails"]["topicCategories"]` and we take the first link by default. These are links to Wikipedia, and while we can't confirm for sure, we use [this list](https://en.wikipedia.org/wiki/List_of_music_genres_and_styles) to seed our enum. 

The following table is for all the genres currently in Matt.FM, it may not be 100% up to date but I will do my best:

| Genre | Color | Color Explination (provided by ChatGPT) |
|---|---|---|
| [Art](https://en.wikipedia.org/wiki/Art_music) | ![#E6CCFF](https://placehold.co/10x10/e6ccff/e6ccff.png)#E6CCFF | Represents creativity, elegance, and sophistication often associated with classical and refined music. |
| [Avant-Garde](https://en.wikipedia.org/wiki/Avant-garde_music) | ![#A3FFD9](https://placehold.co/10x10/a3ffd9/a3ffd9.png)#A3FFD9 | Evokes a sense of innovation, experimentation, and unconventional thinking. |
| [Experimental](https://en.wikipedia.org/wiki/Experimental_music) | ![#FFFFB3](https://placehold.co/10x10/ffffb3/ffffb3.png)#FFFFB3 | Reflects curiosity, novelty, and the openness to explore new sounds and concepts. |
| [Blues](https://en.wikipedia.org/wiki/Blues) | ![#A3FFD9](https://placehold.co/10x10/a3ffd9/a3ffd9.png)#A3FFD9 | Resembles the calming and reflective nature often found in blues music. |
| [Country](https://en.wikipedia.org/wiki/Country_music) | ![#FFD1D1](https://placehold.co/10x10/ffd1d1/ffd1d1.png)#FFD1D1 | Elicits a warm and nostalgic feel, akin to the sentimental and storytelling aspects of country music. |
| [Easy Listening](https://en.wikipedia.org/wiki/Easy_listening) | ![#FFD8B1](https://placehold.co/10x10/ffd8b1/ffd8b1.png)#FFD8B1 | Offers a gentle and pleasant vibe, suitable for easy-listening melodies. |
| [Electronic](https://en.wikipedia.org/wiki/Electronic_music) | ![#A3E4E4](https://placehold.co/10x10/a3e4e4/a3e4e4.png)#A3E4E4 | Conjures an electronic, futuristic atmosphere, reminiscent of technology and modernity. |
| [Folk Music](https://en.wikipedia.org/wiki/Folk_music) | ![#C9F1A9](https://placehold.co/10x10/c9f1a9/c9f1a9.png)#C9F1A9 | Brings forth an earthy, organic, and natural connection associated with folk tunes. |
| [Contemporary](https://en.wikipedia.org/wiki/Contemporary_music) | ![#FFC6B3](https://placehold.co/10x10/ffc6b3/ffc6b3.png)#FFC6B3 | Combines a modern touch with traditional elements, symbolizing contemporary folk music's fusion. |
| [Hip Hop](https://en.wikipedia.org/wiki/Hip_hop_music) | ![#E0E0E0](https://placehold.co/10x10/e0e0e0/e0e0e0.png)#E0E0E0| Provides a neutral backdrop that contrasts the genre's vibrant and dynamic culture. |
| [Jazz](https://en.wikipedia.org/wiki/Jazz) | ![#D6B3FF](https://placehold.co/10x10/d6b3ff/d6b3ff.png)#D6B3FF | Exudes the sophisticated, smooth, and often improvisational qualities of jazz music. |
| [Pop](https://en.wikipedia.org/wiki/Pop_music) | ![#FFCCCC](https://placehold.co/10x10/ffcccc/ffcccc.png)#FFCCCC | Radiates a youthful, fun, and catchy essence, synonymous with popular music. |
| [Rhythm and Blues](https://en.wikipedia.org/wiki/Rhythm_and_blues) | ![#E0E0FF](https://placehold.co/10x10/e0e0ff/e0e0ff.png)#E0E0FF | Represents the emotional depth and soulful tones found in R&B music. |
| [Indie Rock](https://en.wikipedia.org/wiki/Indie_rock) | ![#B2E8D8](https://placehold.co/10x10/b2e8d8/b2e8d8.png)#B2E8D8 | Captures the indie genre's independent spirit, creativity, and sometimes dreamy soundscapes |
| [Rock](https://en.wikipedia.org/wiki/Rock_music) | ![#E6E6E6](https://placehold.co/10x10/e6e6e6/e6e6e6.png)#E6E6E6 | Presents a balanced and neutral backdrop for the diverse world of rock music. |
| [Metal](https://en.wikipedia.org/wiki/Heavy_metal_music) | ![#B3B3B3](https://placehold.co/10x10/b3b3b3/b3b3b3.png)#B3B3B3 | Symbolizes the metallic, heavy sound while maintaining a lighter, aesthetic touch. |
| [Punk Rock](https://en.wikipedia.org/wiki/Punk_rock) | ![#FF9999](https://placehold.co/10x10/e6e6e6/e6e6e6.png)#FF9999 | Expresses the energetic, rebellious, and sometimes abrasive nature of punk rock. |
| [Religious](https://en.wikipedia.org/wiki/Religious_music) | ![#FFFFE0](https://placehold.co/10x10/ffffe0/ffffe0.png)#FFFFE0 | Conveys purity, spirituality, and reverence often associated with religious musical expressions. |
| [Children's](https://en.wikipedia.org/wiki/Children%27s_music) | ![#FFFF99](https://placehold.co/10x10/ffff99/ffff99.png)#FFFF99 | Portrays a cheerful, playful, and childlike atmosphere fitting for kids' music. |