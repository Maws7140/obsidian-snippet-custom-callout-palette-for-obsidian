---
schema: 1
type: snippet
name: "Custom Callout Palette for Obsidian"
tagline: "Obsidian CSS snippet that adds semantic callout types for notes, dashboards, study reviews, project planning, and troubleshooting."
description: |
  Credit: Made by [Pilly-boi](https://www.reddit.com/user/Pillly-boi/) E
  
  ## What it does
  
  - Adds custom callout types like `[!urgent]`, `[!definition]`, `[!decision]`, `[!evaluation-good]`, and `[!stuck]`.
  - Uses separate light and dark color palettes.
  - Uses Obsidian's built-in callout variables: `--callout-color` and `--callout-icon`.
  - Overrides grey card backgrounds from other callout snippets by tinting matching callouts directly.
  - Keeps the snippet portable: no plugin dependency and no theme dependency.
  
  ## Install
  
  1. Install palette file: `custom-callout-palette.css` 
  2. Copy that file into your vault's `.obsidian/snippets/` folder.
  3. In Obsidian, go to **Settings → Appearance → CSS snippets**.
  4. Enable the chosen snippet.
  
  > [!caution] Enable one palette at a time
  > These variants target the same callout IDs, so enabling more than one at once can cause whichever CSS loads last to win.
  
  ## Example
  
  
  > [!urgent] Deadline risk
  > Handle this before anything else.
  
  > [!definition] Definition
  > A callout type for key terms.
  
  > [!decision] Decision
  > Record what was chosen and why.
  
  
  ## Included callout types
  
  | Group | Callout types |
  | --- | --- |
  | Red | `evaluation-bad`, `bug`, `danger`, `error`, `fail`, `failure`, `missing`, `urgent` |
  | Orange | `alert`, `important`, `todo`, `to-do` |
  | Gold | `assessment-neutral`, `attention`, `caution`, `inspect`, `hint`, `stuck` |
  | Green | `completed-tasks`, `evaluation-good`, `goal`, `success`, `tip` |
  | Blue | `abstract`, `faq`, `info`, `link`, `note` |
  | Teal | `calculation`, `definition`, `equation`, `quote`, `reference`, `review`, `rule` |
  | Purple | `advanced`, `decision`, `idea`, `inspiration`, `reflection`, `thought` |
  
  
author: Maws7140
categories:
  - ui-tweak
  - layout
  - colors
  - editor
tags:
  - callouts
  - color
screenshots:
  - https://i.imgur.com/OXDw6fX.png
  - https://i.imgur.com/CUkoPoo.png
  - https://i.imgur.com/DcusA04.png
  - https://i.imgur.com/53dnDfH.png
  - https://i.imgur.com/ACnmNIV.png
  - https://i.imgur.com/77csJmK.png
environment:
  obsidian_version: "unknown"
  theme: "Minimal"
  os: "Windows"
files:
  - path: ".obsidian/snippets/custom-callout-palette.css"
    type: css
    size: 5297
---

# Custom Callout Palette for Obsidian

Obsidian CSS snippet that adds semantic callout types for notes, dashboards, study reviews, project planning, and troubleshooting.

## Description

Credit: Made by [Pilly-boi](https://www.reddit.com/user/Pillly-boi/) 

## What it does

- Adds custom callout types like `[!urgent]`, `[!definition]`, `[!decision]`, `[!evaluation-good]`, and `[!stuck]`.
- Uses separate light and dark color palettes.
- Uses Obsidian's built-in callout variables: `--callout-color` and `--callout-icon`.
- Overrides grey card backgrounds from other callout snippets by tinting matching callouts directly.
- Keeps the snippet portable: no plugin dependency and no theme dependency.

## Install

1. Install palette file: `custom-callout-palette.css` 
2. Copy that file into your vault's `.obsidian/snippets/` folder.
3. In Obsidian, go to **Settings → Appearance → CSS snippets**.
4. Enable the snippet.

## Included callout types

| Group | Callout types |
| --- | --- |
| Red | `evaluation-bad`, `bug`, `danger`, `error`, `fail`, `failure`, `missing`, `urgent` |
| Orange | `alert`, `important`, `todo`, `to-do` |
| Gold | `assessment-neutral`, `attention`, `caution`, `inspect`, `hint`, `stuck` |
| Green | `completed-tasks`, `evaluation-good`, `goal`, `success`, `tip` |
| Blue | `abstract`, `faq`, `info`, `link`, `note` |
| Teal | `calculation`, `definition`, `equation`, `quote`, `reference`, `review`, `rule` |
| Purple | `advanced`, `decision`, `idea`, `inspiration`, `reflection`, `thought` |

## Example


> [!urgent] Deadline risk
> Handle this before anything else.

> [!definition] Definition
> A callout type for key terms.

> [!decision] Decision
> Record what was chosen and why.

## Screenshots

![Screenshot 1](https://i.imgur.com/OXDw6fX.png)

![Screenshot 2](https://i.imgur.com/CUkoPoo.png)

![Screenshot 3](https://i.imgur.com/DcusA04.png)

![Screenshot 4](https://i.imgur.com/53dnDfH.png)

![Screenshot 5](https://i.imgur.com/ACnmNIV.png)

![Screenshot 6](https://i.imgur.com/77csJmK.png)
## Installation

1. Download `snippet.css` from this repo
2. Place it in your vault's CSS snippets folder
3. Enable it in Settings > Appearance > CSS Snippets

---
*Published via [Vault Hub](https://obsidianvaulthub.com)*
