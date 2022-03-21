# Docs

- [Docs](#docs)
  - [About ZZTetris](#about-zztetris)
  - [Directory Structure](#directory-structure)
    - [`assets/fonts`](#assetsfonts)
    - [`assets/icons`](#assetsicons)
      - [`assets/icons/dark.svg`](#assetsiconsdarksvg)
    - [`assets/pieceSprite`](#assetspiecesprite)
    - [`assets/sfx`](#assetssfx)
  - [`rotationSystem.js`](#rotationsystemjs)
  - [Modes](#modes)
    - [Practice (`index.html` + `zztetris.js`)](#practice-indexhtml--zztetrisjs)
    - [Cheese (`cheese.html` + `cheese.js`)](#cheese-cheesehtml--cheesejs)
    - [4-Wide (`4w.html`+ `4w.js`)](#4-wide-4whtml-4wjs)
    - [Gravity (`grav.html` + `grav.js`)](#gravity-gravhtml--gravjs)

## About ZZTetris

[Project Discord](https://discord.gg/Z3qDF4DVxJ)

A tetris client with a name that starts with zz so you can type zz and have it autocomplete

Forked from [aznguy's schoolteto](https://github.com/aznguymp4/schoolTeto) with a number of features added

Inspired by fio's four-tris

## Directory Structure

All non-code files (not `.js`, `.css`, `.html`, etc.) with the exception of the README and other markdowns should be in the `assets` directory in its specific subdirectory

### `assets/fonts`

Stores font files

### `assets/icons`

Stores icons and symbols

#### `assets/icons/dark.svg`

Buttons on mobile devices

### `assets/pieceSprite`

Piece skins

### `assets/sfx`

Soundpacks and sound effects

## `rotationSystem.js`

Rotation system and kick tables

## Modes

### Practice (`index.html` + `zztetris.js`)

Similar to TETR.IO's zen mode

### Cheese (`cheese.html` + `cheese.js`)

Artificial cheese layers

### 4-Wide (`4w.html`+ `4w.js`)

4-Wide practice

### Gravity (`grav.html` + `grav.js`)

Practice but with max gravity
