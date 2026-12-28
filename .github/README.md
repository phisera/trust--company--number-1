# Trust (Company) Number 1

A 2D deduction puzzle game built with Godot 4.4, made by Mudpond Games for [Brackeys Game Jam 2026.2](https://itch.io/jam/brackeys-16/rate/4937978).

**[Play now in your browser on itch.io](https://mudpondgames.itch.io/trust-company-no-1)**

![Trust (Company) No. 1 cover art](/assets/misc/cover_630x500.png)

You are a literal trust fund baby. Your late grandfather has left you a portfolio of profitable companies, a pile of money, and a few embezzlers hidden among the staff. Read the quarterly statements, work out who is stealing, and move every culprit into Company #1, where Grandpapi's portrait can keep an eye on them.

## Features

- 20 levels, growing from three companies to six
- A voiced, interactive tutorial with branching dialogue
- Quarterly financial statements, with past quarters available to review
- Drag-and-drop play that needs only a mouse
- Original art, animation, music, and voice acting

## How to play

1. Drag employees between companies. Each company has a limited number of seats.
2. Press **next quarter** to receive a financial statement.
3. Compare statements to deduce who is guilty by process of elimination.
4. Move every embezzler, and nobody else, into Company #1.

You pass the level when a quarter's total comes to exactly $0, meaning every company has covered its fee. You lose if your fortune runs out.

### Quarterly accounting

| Event | Effect |
| --- | --- |
| Company with no embezzlers | +$100 |
| Company with at least one embezzler | $0 |
| Company #1, whoever is in it | +$100 |
| Fee for each company | -$100 |
| Each innocent employee in Company #1 | -$100 |

### Controls

| Input | Action |
| --- | --- |
| Left-click and drag | Move an employee |
| Left-click | Press buttons and advance dialogue |
| Click, Enter, or Esc | Skip the intro |

## Getting started

```bash
git clone https://github.com/phisera/trust--company--number-1.git
cd trust--company--number-1
```

### Run the web build

The repository includes an exported web build. Serve it over HTTP, since browsers will not load it correctly from a `file://` path:

```bash
python3 -m http.server 8000 --directory export/web
```

Then open <http://localhost:8000>.

### Run from source

1. Install [Godot 4.4](https://godotengine.org/download/archive/).
2. In the Project Manager, choose **Import** and select `project.godot`.
3. Press **F5** to run the game.

The project enables the Godot Super-Wakatime time-tracking plugin, which is not needed to play. If you don't use it, disable it under **Project > Project Settings > Plugins**.

### Export

A Web preset named `gamejam` is defined in `export_presets.cfg`. Install the matching export templates, then use **Project > Export**, or run this with Godot on your `PATH`:

```bash
godot --headless --export-release "gamejam" export/web/index.html
```

This overwrites the web build in `export/web/`.

## Project structure

| Path | Contents |
| --- | --- |
| `scenes/` | Title, intro, level selection, and dialogue box scenes |
| `scenes/levels/` | The 20 level scenes |
| `scripts/game/` | Core rules: `game.gd` (accounting, win/lose), `employee.gd` (dragging, seating), `room.gd` (seat limits) |
| `scripts/screens/` | Title, intro, and level selection logic |
| `scripts/ui/` | Buttons, popups, help, credits, and the dialogue box |
| `scripts/autoload/` | Global scripts for music and tutorial state |
| `dialogue/` | Tutorial script |
| `assets/` | Art, video, fonts, music, sound effects, and voice clips |
| `addons/` | Third-party Godot plugins |
| `export/web/` | Exported web build |

## Credits

- **Soph:** code, development, level design, prototyping, story, sound design, sound effects, testing
- **Chloe:** art, sprites and animation, intro animation, game page art, music, voiceover, research

### Third-party components

- [Dialogue Manager](https://github.com/nathanhoad/godot_dialogue_manager) by Nathan Hoad and contributors (MIT)
- Godot Super-Wakatime by Bartosz Budnik and Fox Ellison-Taylor (MIT)
- Bree Serif and Schoolbell fonts; license texts are in `assets/ui/fonts/`

## License

- **Code:** [MIT License](/LICENSE), copyright 2026 Mudpond Games (Soph and Chloe).
- **Game assets:** the original art, animation, music, sound effects, and voice acting are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), including where they appear in the web build. They are not covered by the MIT License.
- **Third-party components:** plugins and fonts keep their own licenses, as listed above.
