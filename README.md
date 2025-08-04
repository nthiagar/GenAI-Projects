# 🤖 GenAI Projects

A small collection of personal generative AI projects I've been experimenting with. These are early-stage ideas that explore the creative and evaluative potential of LLMs across storytelling and music. Built mostly for fun and learning!

---

## 🧸 Bedtime Story Generator with LLM Judge

Generate a personalized bedtime story for kids using OpenAI’s GPT model, then have it scored by an AI judge based on how simple, engaging, and meaningful it is.

### 🛠️ Features
- 🎨 Choose a story **tone**, **characters**, and **moral lesson**
- ✍️ Story is generated using **GPT-3.5-turbo**
- 🧠 AI Judge scores the story on 4 criteria:
  - Simplicity & age-appropriateness
  - Engagement & creativity
  - Strength of the moral
  - Language clarity
- 🔁 Modular prompt builder with few-shot examples

### 🧩 How it Works
```

[User Input]
↓
[Prompt Builder (style + moral + characters)]
↓
[Story Generator (LLM)]
↓
[Story Output]
↓
[Judge (LLM Scoring)]
↓
[Score + Feedback]

```

### ▶️ Example Input
- **Style**: silly  
- **Characters**: Cinderella, a carrot named John, Ronnie the raccoon  
- **Moral**: creativity  
- **Prompt**: the characters have a dance party in the forest

### 💬 Example Output
```

Here's your story, little one! ✨
...
Total Score: 17/20
What the story did well: Fun characters and imaginative plot!
What could be improved: Moral could be made clearer.

````

### ⚙️ Requirements
```bash
pip install openai==0.28
````
---

## 🎵 AI-Curated Spotify Playlist Generator

Uses **Cohere's LLM** + **Spotify API** to generate a custom playlist based on a mood, genre, and your favorite artists/songs — with real-time Spotify validation and automatic replacements for made-up entries.

### 🛠️ Features

* 💬 LLM generates playlist based on mood, genre, and inspiration
* 🔍 Verifies that all songs exist on **Spotify**
* 🔄 Replaces fake/missing songs with **similar real songs**
* 📜 Output is a clean list like `"Song Title" by Artist`

### ▶️ Sample Input

* **Mood**: dreamy
* **Genre**: pop
* **Artists**: Taylor Swift, Sabrina Carpenter, Tate McRae
* **Songs**: "very first night" by Taylor Swift, "love me harder" by Ariana Grande

### 💬 Sample Output

```
Playlist complete 🎶. 15 songs verified on Spotify.

"Sunflower" by Harry Styles  
"Eyes Closed" by Halsey  
...  
```
### ⚙️ Requirements

```bash
pip install cohere
pip install spotipy
```
---

⚠️ This project uses a .env file to manage API keys. Please create a .env file in the root directory with the following variables:
```
OPENAI_API_KEY=your-key-here
COHERE_API_KEY=your-key-here
SPOTIFY_CLIENT_ID=your-client-id
SPOTIFY_CLIENT_SECRET=your-client-secret
```

Feel free to fork, build on top, or just explore the ideas 💡
