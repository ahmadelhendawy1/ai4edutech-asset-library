# AI4EduTech Asset Library

**Made by Ahmad Elhendawy · [AI4EduTech.com](https://ai4edutech.com)** · License: CC BY 4.0

Direct file links: `https://raw.githubusercontent.com/ahmadelhendawy1/ai4edutech-asset-library/main/<path>`.

Ready-made pictures for building lesson videos for Egyptian and Arab classrooms: characters in many poses and styles, objects, backgrounds, flags and motion helpers. They're made so an AI agent can **assemble** a video, either as code-based motion graphics (HTML/CSS/JS) or as a real 3D cartoon with Google Flow / Veo, without having to invent its own pictures.

**The skill that uses this library is on GitHub:** https://github.com/ahmadelhendawy1/ai4edutech-video-skill

## Start with `index.json`

Agents should read [`index.json`](index.json), not browse folders. Every entry has a direct link.

| Section | What it holds |
|---|---|
| `characters` | 12 characters, each with a fixed description prompt, a reference picture and its poses per style |
| `objects` | 636 objects, by category, with English and Arabic names |
| `styles` | 7 picture styles (prompt recipes) + 50 code-drawn motion styles |
| `settings` | 66 backgrounds per style, plus 9 camera moves as prompt and code blocks |
| `motion_helpers` | 15 hand actions, 43 step-by-step changes (ice melting, seed growing, ...) |
| `flags` | 249 countries, all 22 Arab League members included, flat and waving |
| `rules` | naming pattern, sizes and the rules that keep new pictures consistent |

Lookup path: **style → character → pose**. Changing one word swaps the look of the whole video.

## Folder pattern

```
characters/<style>/<character>/<pose>.png     transparent cut-out (for motion graphics)
original/characters/<style>/<character>/<pose>.jpg   plain light-grey background (for Flow / Veo ingredients)
thumb/<same path>.jpg                           256 px preview
objects/<category>/<slug>.png
backgrounds/<style>/<scene>.jpg
mouths/3d/<character>/<shape>.png               lip-sync shapes
hands/3d/<action>.png   states/3d/<sequence>_<step>.png
flags/flat/<code>.png   flags/wave/<code>.png
```

Direct link to any file:
`https://raw.githubusercontent.com/ahmadelhendawy1/ai4edutech-asset-library/main/<path>`

## Characters

| id | Name | Role |
|---|---|---|
| gedo | Gedo Hassan (جدو حسن) | grandfather |
| teta | Teta Zeinab (تيتا زينب) | grandmother |
| mona | Ms. Mona (ميس منى) | teacher |
| karim | Mr. Karim (مستر كريم) | teacher |
| salma | Dr. Salma (دكتورة سلمى) | scientist |
| omar | Omar (عمر) | boy pupil |
| yassin | Yassin (ياسين) | boy pupil |
| malak | Malak (ملك) | girl pupil |
| nour | Nour (نور) | girl pupil |
| zaki | Zaki (زكي) | robot helper |
| kitto | Kitto (كيتو) | cat mascot |
| hoody | Hoody (هودي) | owl mascot |

Styles available now: **3d** (master, all 12), **comic**, **watercolor**, **paper** (all 12), **flat**, **clay**, **felt** (first four characters). Missing styles are made on demand from the 3d picture with the recipe in `index.json`, then saved back here.

## Rules for using it

- Never let an image or video model draw text, letters or numbers. Add all words, Arabic and English, afterwards in the editor or code.
- For Flow / Veo, use the `original` pictures as ingredients or start frames, ask for clips **without speech**, and lay your own narration on top.
- Keep shots short (about 8 seconds) and start each one from a library picture so characters don't drift.

## Downloading

Download only the files a video needs, one by one, from the direct links, and cache them. Don't clone the whole repo (about 1.4 GB). The skill's `scripts/library.py` does this for you, and waits and retries if GitHub says "too many requests":

```bash
python scripts/library.py fetch characters/3d/nour/wave.png objects/food/red-apple.png --out assets/
python scripts/library.py fetch --storyboard storyboard.json --out assets/
```

If you really need a whole folder, use a sparse checkout:

```bash
git clone --filter=blob:none --no-checkout --depth 1 https://github.com/ahmadelhendawy1/ai4edutech-asset-library lib
cd lib && git sparse-checkout set --no-cone index.json "characters/3d/nour/*" && git checkout main
```

## License

CC BY 4.0. Credit: AI4EduTech (ai4edutech.com).
