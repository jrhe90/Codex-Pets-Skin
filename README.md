# Codex Pets Skin

Original, installable custom pets for [OpenAI Codex](https://developers.openai.com/codex/app/settings#codex-pets).

## Opti

Opti is a cute humanoid coding companion: glossy white armor, a dark expressive faceplate, blue eyes, and a cyan chest light. It is an original design, with no Tesla logos, trademarks, or copied commercial robot details.

![Opti idle animation](pets/opti/previews/idle.gif)

### Install

```bash
git clone https://github.com/jrhe90/Codex-Pets-Skin.git
mkdir -p ~/.codex/pets
cp -R Codex-Pets-Skin/pets/opti ~/.codex/pets/
```

Then open Codex and go to **Settings → Appearance → Pets**, refresh custom pets, select **Opti**, and type `/pet`.

### Animation demos

| Idle | Running right | Waving |
| --- | --- | --- |
| ![Idle](pets/opti/previews/idle.gif) | ![Running right](pets/opti/previews/running-right.gif) | ![Waving](pets/opti/previews/waving.gif) |

| Jumping | Waiting | Working |
| --- | --- | --- |
| ![Jumping](pets/opti/previews/jumping.gif) | ![Waiting](pets/opti/previews/waiting.gif) | ![Working](pets/opti/previews/working.gif) |

| Review | Failed | Running left |
| --- | --- | --- |
| ![Review](pets/opti/previews/review.gif) | ![Failed](pets/opti/previews/failed.gif) | ![Running left](pets/opti/previews/running-left.gif) |

## Pet package

Each pet is self-contained under `pets/<pet-id>/`:

```text
pets/opti/
├── pet.json
└── spritesheet.webp
```

Opti is a Codex v2 pet: its transparent WebP spritesheet is 1536×2288 pixels and `pet.json` declares `spriteVersionNumber: 2`.

## License

The code, documentation, and Opti artwork in this repository are available under the [MIT License](LICENSE).
