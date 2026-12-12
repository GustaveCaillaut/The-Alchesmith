# ⚒️ The Alchesmith

> A magical blacksmithing game in virtual reality: draw runes, forge weapons, and feel it through visuo-haptic illusions.

<p align="center">
  <img src="The_Alchesmith/Content/illustration_forge_fire_element.png" alt="Screenshot of forging in The Alchesmith" width="45%">
  <img src="The_Alchesmith/Content/illustration_magic_book.png" alt="Screenshot of the magic book in The Alchesmith" width="45%">
</p>


🎬 **[Watch the demo video](https://peertube.rezal-mdm.com/w/oQzXhnUnkSQDEAFCyacpdE)**

---

## Concept

You play as a blacksmith-alchemist. Customers place orders, they need weapons to find different kinds of monsters. To fulfill them, you draw elemental runes, combine them to create powerful versions, exploiting the monster's weaknesses. Forge the weapon with a hammer on the anvil, and send it off to battle.

The game was built as an **engineering school project**. It also has a research goal: study **visuo-haptic illusions**. A **Vive Tracker** attached to a real object gives virtual interactions a physical feel.

## Features

- 🪄 **AI rune recognition**: the player draws a rune in VR, and a CNN (exported to ONNX and run inside Unreal) classifies it among **9 elements**: Air, Fire, Earth, Light, Darkness, Lightning, Magnetism, Mountain, Steel.
- 🔨 **Hammer forging**: physics-based hammer collisions on the anvil, a forging mini-game and destructible objects.
- 🎵 **Music per element**: each element has its own track, synced with gameplay through cue markers, like a rhythm game.
- 📖 Interactive **rune grimoire** with turning pages.
- 👹 **Orders and fights**: customers place orders, the forged weapon goes into battle, and the player gets the outcome. A tier system tracks the player's progression.
- ✋ **Visuo-haptic illusions** with a Vive Tracker.

## Tech stack

| | |
|---|---|
| Engine | Unreal Engine **5.3** (Blueprints + C++) |
| VR | OpenXR, ViveOpenXR, Vive Tracker, hand tracking |
| AI | Rune recognition CNN (64×64 images) → **ONNX** → ONNX Runtime in C++ |

The main C++ code lives in [`The_Alchesmith/Source/The_Alchesmith`](The_Alchesmith/Source/The_Alchesmith).

> ⚠️ The repository is about 2 GB because of 3D and audio assets.

## Team

- **Gustave Caillaut**
- **Morgan Aubert**
- **Aliocha Seror**
- **Zéphyr de Rivière**
- **Gabriel Vandersippe**

## License and credits

The code is published **read-only**, see [LICENSE.md](LICENSE.md).

The project uses **third-party assets** (3D models, VFX, sounds) that belong to their authors and are not covered by the repository license: Unreal Starter Content, VR Template, Fab packs (hammers, anvil, sword, wand), Mega Magic VFX Bundle, Vefects Zap VFX, and other resources.
