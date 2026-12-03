# Westruun City Map

[![Watch the demo on YouTube](docs/video-thumb.jpg)](https://www.youtube.com/watch?v=tLaaP4jXguc)

▶️ [Watch the demo on YouTube](https://www.youtube.com/watch?v=tLaaP4jXguc): real Foundry footage of the city map, the location journals and scenes, the NPCs and the GM panel.

**A whole city, ready to explore.** A free module for **D&D 5e** on **Foundry VTT v14**, by [Arcano Lab](https://www.patreon.com/arcanolab). The city of Westruun (Tal'Dorei) with a 16k map, a journal and a scene for every location, 56 NPCs, day and night lights, weather and music. In English and Brazilian Portuguese. **Beta.**

![The city of Westruun: wards, gates and locations](docs/01-city-map.jpg)

## Why

I run a campaign set in Tal'Dorei, and my players were about to spend a lot of sessions in Westruun. I wanted a city they could actually explore, not a picture with pins on it. So the map is not painted: the whole city is a 3D scene (every house, wall, tree and field is a model), rendered from above at 16384 × 12288, and every place on it opens a journal, a scene and the people who live there. It grew way past prep for one table, so it became a module, and it's free.

## Features

### A 16k map you can zoom into
![The Public Forum and the Margrave's Keep at full zoom](docs/02-map-detail.jpg)

- One scene with the city at **16384 × 12288**. Streets and roofs hold up when you zoom all the way in.
- The title, the **8 wards**, the gates and the name of **every location** are separate labels. The GM shows or hides each one as the party discovers the city.
- **601 lights** on streets, landmarks, gates and house windows. They turn on at night, following the world clock.
- Clouds over the city, rain, fog and birds (FXMaster), and lightning striking Greystone Tower (Sequencer + JB2A). Without those modules the city still works, you just don't get the weather.
- 14 ambient sounds placed on the map and **5 playlists** (30 tracks) sorted by moment of play: city, tavern, temples, tension and battle.

### A journal for every place
![Illustrated scenes for the locations](docs/03-location-scenes.jpg)

- **41 locations** in 8 wards, each with its own journal: a description the players can read, a read-aloud text, a GM guide (who runs it, opening hours, danger, senses, services and prices, a secret), adventure hooks and a rumor table.
- An overview journal for every ward, and a players' map of the city.
- Only the **Description** page is visible to players. Everything else stays with the GM until you decide otherwise.
- Journals open in a light parchment theme, without changing the theme of the rest of Foundry.

### One scene for every illustration
![A location scene: the Softsky Bakery](docs/04-location-scene.jpg)

- **53 ready scenes**, one for every illustration, sorted in folders by ward.
- Inside the journal, on top of each illustration, the GM gets two buttons: **Activate scene** (takes every player there) and **View only me** (opens it just for you).
- Each scene has a marker that opens the journal of that location.

### 56 NPCs with sheet, portrait and token
![NPC tokens](docs/05-npc-tokens.jpg)

- Every NPC has a **sheet** (built from an SRD stat block), a full-body **portrait**, a **token** and a journal with how to play them: a quote, attitude, what they want, what they know and a secret.
- NPCs are linked from the journals of the places where you find them.
- Five historical figures of the city have their own journals too.

### GM panel
![The Westruun GM panel](docs/06-gm-panel.png)

- **What players see:** discovered only, show all or hide all. Per location, three switches: the pin on the map, the journal and the name label.
- **City:** house lights on or off, tower lightning on or off.
- **Tidy up:** *Organize journals* puts every journal back in its folder with the pages in order; *Update and repair* brings a world up to the current version of the module without recreating anything.
- A filter to find a location by name, and the status of FXMaster, Sequencer and JB2A.

### Update and repair
For a world that imported an older version, or lost images after an update:

- NPCs and journals from an old import are recognized by name and brought to the current version: portraits, tokens, location images and pages.
- If the city scene was deleted by accident, it is created again (map, pins, labels, lights, wards and sounds), linked to the journals you already have.
- Image and sound paths that no longer exist are replaced by the current file.
- A report in the chat, for the GM only, lists what was done and anything that is still missing.

## Installation

In Foundry, go to **Add-on Modules → Install Module** and paste this manifest URL:

```
https://github.com/arcanolab/arcano-westruun/releases/latest/download/module.json
```

Foundry also installs **Arcano Lab Hub**, which adds the Arcano Lab button where the Westruun panel opens.

## How to use

1. Enable **Westruun** in your world.
2. Open the compendium **Westruun (EN)** or **Westruun (PT-BR)**, open the Adventure and click **Import**. The module builds the city in about a minute.
3. Open the scene **Westruun**.
4. Open the GM panel from the **Arcano Lab** button on the scene controls and choose what the players see.

Already have Westruun in your world? Click **Import** again (or **Update and repair** in the panel) and confirm: nothing is duplicated. Deleted the city map by accident? Do the same and the scene comes back.

## Requirements

- Foundry VTT **v14**
- D&D 5e system **5.0** or newer
- [Arcano Lab Hub](https://github.com/arcanolab/arcano-hub) (installed automatically)
- Optional: **FXMaster** (clouds, rain, fog and birds), **Sequencer** and **JB2A** (lightning and the storm cloud over Greystone Tower)

## How it works

The Adventure in the compendium is only the door. When you click Import, the module builds the city from its own data files (`data/westruun_en.json` or `data/westruun_pt.json`), which are always the current version. There is no exported snapshot to go stale, and *Update and repair* compares your world with the same files.

## Settings

- **Module language:** follow Foundry, English or Português. Set per user. It changes the panel, the buttons and the messages; the journals stay in the language the city was built in.
- **Journals in light theme:** on by default, for the whole world.

## For developers

```js
const api = game.modules.get("arcano-westruun").api;
await api.instalar({ lang: "en" });   // build the city (or offer the repair if it already exists)
await api.reparar();                  // update and repair a world that already has Westruun
await api.organizarDiarios();         // journals back in their folders, pages in order
await api.curarCaminhos();            // replace broken image and sound paths, returns a report
api.Painel.abrir();                   // open the GM panel
api.cenaWestruun();                   // the city scene
```

## Languages

English and Português (Brasil).

## Beta

A lot is still being tested and may change. Many scenes and illustrations are provisional, and battle maps for the locations are on the way. Tell me what breaks, what is confusing and what is missing.

## Support

Bugs and suggestions: [open an issue](https://github.com/arcanolab/arcano-westruun/issues).

If you like it, follow and support Arcano Lab on [Patreon](https://www.patreon.com/arcanolab). The module stays free for everyone.

## Disclaimer

Unofficial fan content. This module is based on the world of Tal'Dorei, described in *Tal'Dorei Campaign Setting Reborn*. Westruun, Tal'Dorei, Exandria and the names, places and characters of that setting belong to Critical Role and Darrington Press. All rights are theirs. Arcano Lab is not affiliated with or endorsed by Critical Role, Darrington Press or Wizards of the Coast. A lot was adapted, changed or made up for the table.

Buy the official book: [Tal'Dorei Campaign Setting Reborn on D&D Beyond](https://marketplace.dndbeyond.com/settings/SRC-00123).

Music, fonts and rules credits: see `CREDITOS.md` and the **Credits and rights** journal inside the module.

---

### Em português

A cidade de Westruun (Tal'Dorei) inteira para Foundry VTT v14 e D&D 5e: mapa em 16k com nomes que o mestre revela aos poucos, um diário e uma cena para cada um dos 41 locais, 56 NPCs com ficha, retrato e token, luzes de dia e de noite, nuvens, chuva e raios na Torre de Ardósia, sons, 5 playlists e um painel do mestre. Em português e inglês. Para instalar, use o manifesto acima; depois abra o compêndio Westruun (PT-BR), abra a Aventura e clique em Importar. Quem já tem a cidade no mundo clica em Importar de novo (ou em Atualizar e reparar, no painel) para trazer tudo para a versão atual.
