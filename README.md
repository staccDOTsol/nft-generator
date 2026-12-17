<a href="https://fullstacc.fun"><img src="https://fullstacc.fun/hero.svg" alt="FullStacc Radio — Night Shift 24/7. Listen live." width="100%"></a>

▶ **[Listen live — FullStacc Radio 24/7](https://fullstacc.fun)** · [Embed the player](https://fullstacc.fun/embed) · [Stream URL](https://fullstacc.fun/stream)

---

# NFT Image Generator

## Setup

```bash
yarn install
```

## Usage

1. Checkout the [ART_SPEC.md](./ART_SPEC.md) for info on how to structure your raw assets.
2. Place your properly structured assets in the `inputs` folder.
3. Edit the [settings.js](./settings.js) file and make sure that file is correctly configured for your specific project.
4. Run `yarn createAll`

## Commands

```bash
yarn createAll

# createAll runs all these commands in order
# They can be ran individually for debugging
yarn createLayers
yarn createMeta
yarn createImages

# after your output has been generated you can run this command to double check things were generated correctly
yarn verifyAssets
```
