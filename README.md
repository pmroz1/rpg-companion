# RPG Companion

A Dungeons & Dragons 5e companion that runs in the browser. Players get a character sheet, and dungeon masters get a bestiary, session notes and a map editor.

![Dungeon master view with scenes, notes and an Owlbear stat block](docs/images/dm-view.webp)

> **Work in progress.** The features below work today. See [Not finished yet](#not-finished-yet) for the gaps.

## Features

**Character sheet**
- Class, subclass, abilities, skills, hit points, armor class, spell slots, spells, coins, languages and notes
- Your own portrait image
- Saves automatically in your browser
- Right-click the sheet to export the character as JSON, or to open some sections fullscreen

**Dungeon master view**
- Searchable bestiary of 264 creatures with full stat blocks
- Private notes, saved with the session
- Ambient sound from your own audio files
- Party list, loaded from a session file

**Map editor**
- Grid map with monster tokens and text labels that you can move around

![Character sheet for a level 5 wizard](docs/images/character-sheet.webp)

There is no server or account. Characters and sessions stay in your browser's local storage, so clearing site data deletes them.

## Run it

You need Node.js 22, the version used in CI.

```bash
git clone https://github.com/pmroz1/rpg-companion.git
cd rpg-companion
npm ci
npm start
```

Then open http://localhost:4200. The dashboard is still a placeholder, so start from **Character Sheet** or **Game Session** in the menu. The character sheet needs a wide window, around 1900 px.

## Session files

Creating a session in the app starts with an empty party. To load one, save a file like this and choose **Game Session → Load Session**:

```json
{
  "name": "The Lost Mine",
  "notes": "Trapdoor behind the bar, DC 14 Perception.",
  "playerCharacters": [
    {
      "name": "Aria Nightbreeze",
      "race": "human",
      "background": "acolyte",
      "class": "wizard",
      "subclass": "evoker",
      "level": 5,
      "xp": 6500
    }
  ]
}
```

`notes` is optional. Every other field is required, though `class` and `subclass` can be `null`.

## Not finished yet

- Dashboard and player board
- Initiative tracking, fog of war and showing maps to players
- Actions, inventory, features and traits on the character sheet
- Importing an exported character
- Saving maps: they are lost when you leave the editor
- More content: so far there is one race (human), two backgrounds and two spells
- Armor class is not saved with the character

## Development

| Command | What it does |
| :-- | :-- |
| `npm start` | Development server |
| `npm run build` | Production build |
| `npm test` | Unit tests (Vitest) |
| `npm run lint` | ESLint |
| `npm run format` | Prettier |

Built with Angular, PrimeNG, Tailwind CSS and Fabric.js.

```text
src/app/character-sheet   character sheet and its sections
src/app/game-session      sessions and dungeon master view
src/app/map-editor        grid map editor
src/app/core              shared state, forms and session storage
src/data                  D&D reference data: monsters, classes, weapons
```

## Contributors

[pmroz1](https://github.com/pmroz1), [KajetanBilinski](https://github.com/KajetanBilinski), [RRobak](https://github.com/RRobak) and [Saniewski](https://github.com/Saniewski)
