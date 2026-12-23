# Obscure Systems Games DB for MiSTer - Odyssey2 - Videopac

**Public testing release.** Game files are hosted in the OSGDB Internet Archive item and installed through MiSTer Downloader.

All 200 entries and 204 distinct ROM hashes in the current [MAME Videopac catalog](https://github.com/mamedev/mame/blob/master/hash/videopac.xml) were located and verified. The 192-game candidate covers the six console variants, commercial cartridges, prototypes and homebrew. The December 2026 core automatically selects the appropriate console and cartridge hardware from the CRC. Eight utility, diagnostic or module entries are held for review. Chess and Sid the Spellbinder include their game cartridges only; the core embeds the peripheral ROM components. Three MAME-partial game entries (Backgammon, Helicopter Rescue and Puzzle Piece Panic) remain candidates pending hardware tests. [Core documentation](https://github.com/MiSTer-devel/Odyssey2_MiSTer).

### Installation

```ini
[ajgowans/osgdb-odyssey2]
db_url = https://raw.githubusercontent.com/ajgowans/osgdb-odyssey2/db/db.json.zip
```
