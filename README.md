<div align="center">

# 🎬 film-director

### Direct your own 3D film with Claude Code

Every frame is drawn by **code**. No Blender, no AI video, no 3D models to download.<br>
Seven steps, and each one is **checked** before you spend tokens on the next.

<img src="docs/img/film.webp" width="720" alt="Keep the Light On: a small robot lighthouse in a storm, one camera move without a cut">

**Free · runs on your own PC · you decide at every important step**

[📖 Full guide with every prompt](https://guide.nocodehack.io/guides/3d-films-with-claude) · [⚙️ Install](#%EF%B8%8F-install) · [🎥 The seven steps](#-the-seven-steps) · [❓ Questions](#-questions)

</div>

**▶️ [Watch the tutorial and the full film](https://youtu.be/lVBzG0PYHow)**

---

## ⚙️ Install

Open Claude Code and paste:

```text
Install the film-director skill from github.com/nocodehack/film-director into my Claude Code skills folder and check what is missing on my computer.
```

Then close Claude Code, open it in a new empty folder, and type:

```text
/film-director A small robot has one flower. A storm comes, and he has one umbrella.
```

<details>
<summary>Install by hand</summary>

Windows (PowerShell):

```powershell
git clone https://github.com/nocodehack/film-director "$env:USERPROFILE\.claude\skills\film-director"
python -m pip install playwright pillow numpy
```

Mac or Linux:

```bash
git clone https://github.com/nocodehack/film-director ~/.claude/skills/film-director
python3 -m pip install playwright pillow numpy
```

</details>

**You need:** Claude Code, Python 3.10+, Google Chrome and FFmpeg. A graphics card helps a lot for the final render. For the voice, use your own recording or an ElevenLabs key.

---

## ⚡ One message, 37 minutes

A fresh Claude got this skill, one small idea and one voice recording. It had never seen my film. This is what it made, with voice and rain, before anybody touched it:

<img src="docs/img/one-message.webp" width="820" alt="A robot waters his flower, the storm comes, and he gives the flower his umbrella">

<p align="center"><img src="docs/img/test-film.webp" width="560" alt="The robot walks back with the umbrella and holds it over the flower"></p>

It isn't perfect: the walk is hard to see behind the rain. That is what the next rounds are for. The test also showed me where the skill was unclear, so I repaired it before putting it here.

---

## 🎥 The seven steps

| Step | The question | How it is checked |
|---|---|---|
| **1. Script and voice** | Is the voice finished before I draw anything? | Every action sits on its word |
| **2. Storyboard** | Do I like every picture on the page? | **You** say OK. This stop saves the most tokens |
| **3. Character** | Can he do everything the story asks? | All poses on one page |
| **4. Light** | What does the light touch? | The same picture with the light on and off |
| **5. Movement** | What moves first, and what arrives last? | `check_feet.py`: a planted foot slides 0 |
| **6. Camera** | What does the camera follow? | `check_camera.py`: turn speed and jolts on every frame |
| **7. Sound** | Is every word clear on a phone? | **You** listen |

### Find the mistakes while they are cheap

<img src="docs/img/storyboard.webp" width="820" alt="The storyboard: one small picture for every moment of the voice">

### A light must touch something

Left: the lamp is on, but it touches nothing, so he looks like a sticker. Right: the same picture, and his light lands on the rock, the water and his arms.

<img src="docs/img/light-touches.webp" width="820" alt="Left: the light touches nothing. Right: the light touches the rock, the water and his arms">

### Feet first, and the rest follows

<img src="docs/img/walk-first-try-fixed.webp" width="820" alt="Left: the first try, everything moves at once. Right: fixed">

### Plan the camera, then measure it

<img src="docs/img/camera-path.webp" width="820" alt="The camera path as a line, with its table">

---

## 📦 What is inside

### A starter film, so Claude never begins with an empty page

<img src="docs/img/starter.webp" width="820" alt="Pip, a small sprout in a leaf coat, looks at the last light of the forest">

Pip and the last light of the forest: 8 seconds, one camera move, already moving, lit and measured. Your Claude learns from it and then builds **your** character and **your** world.

| File | What it does |
|---|---|
| `starter/index.html` | The camera and the film stock: soft light, blur, glow, grain. |
| `starter/world.glsl` | How things look |
| `starter/story.js` | What moves, when and how much, with tools for word timing, follow-through, camera paths and walks that don't slide |
| `scripts/voice.py` | ElevenLabs voice with the time of every word (your own key) |
| `scripts/render.py` | Draws the frames, can stop and go on |
| `scripts/sheet.py` | All pictures on one page |
| `scripts/check_feet.py` · `check_camera.py` | Measure the slide of the feet, and the speed and jolts of the camera |
| `scripts/openverse.py` | Finds free sounds and saves the credits |
| `scripts/mix.py` · `film.py` | Lower the rain under every word, then make the video |
| `references/prompts.md` | Every message from the video, ready to paste |

---

## ❓ Questions

**Is it one click?** No. My one minute film took many rounds. The skill gives you a much better start and catches the usual mistakes, but you are still the director.

**How much of my plan does it use?** My one minute film, another unfinished film and all the tests took 3% of one week on Max 5x, during the holiday double usage that ends on January 3. Start short, and stay on the storyboard until you like it.

**My first result looks average. What now?** That is normal, mine did too. Go back to the storyboard, say what is wrong in each picture, and don't animate until you like the page. If only one thing is wrong, like the walk or the light, ask for that one thing.

**Do I need Blender or an MCP?** No. Claude writes code, and Chrome draws every frame.

**Which model?** I made the film with Claude Opus 5.6.

**Only for Claude Code?** I made and tested it there. The skill is plain text and Python scripts, so Codex or another coding agent should be able to follow it too, but I haven't tested that yet.

**Mac or Linux?** It should work, but I only tested it on Windows 11.

**Can I make money with my films?** Yes, they are yours. Check the license of every sound you use; the skill saves the credit lines for you.

**Something is wrong?** Open an [issue](https://github.com/nocodehack/film-director/issues) and add the picture that looks wrong.

---

Apache 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). Made by [NoCodeHack](https://www.youtube.com/@nocodehack).
