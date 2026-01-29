# retropie-pi3-build
Reproducible RetroPie build for **Raspberry Pi 3**.

## Goals
- Use **Raspberry Pi OS Lite (32-bit)** flashed via Raspberry Pi Imager
- Enable SSH + set locale/timezone during imaging
- First-boot update & base tooling
- Install RetroPie via official RetroPie-Setup (**Basic Install**)
- Keep everything Pi3-focused (stable + compatible)

## Quick Start
1. Flash OS: `docs/00-imager.md`
2. First boot: `docs/01-first-boot.md` (or run `scripts/00_first_boot.sh`)
3. Install RetroPie: `docs/02-install-retropie.md` (or run `scripts/01_install_retropie_basic.sh`)

## Scope
- Target hardware: Raspberry Pi 3 / 3B / 3B+
- OS: Raspberry Pi OS Lite (32-bit)
- RetroPie: official RetroPie-Setup

## Notes
This repo is intended to be **repeatable**: rebuild from scratch with the same steps and scripts.
