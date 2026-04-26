# Mizuka Core

The main component is the application itself, which loads and connects its internal modules.

---

## External structure: dependencies and resources

From the outside, the application uses external files to work, namely:

### Libraries (`libraries/`)

They are divided into 3 types for a clear structure:

- `classes/` — contains libraries loaded through the class‑path system.  
- `modules/` — contains libraries loaded through the module system.  
- `bin/` — contains binary files (including JavaFX).

### Resources (`res/`)

Resources are defined by the application via the `resources.properties` file (properties format with variables):

- **audio** — audio files  
- **lang** — localization  
- **mods** — mods (optional)  
- **styles** — styles  
- **visual** — UI elements
- **Licenses** — license files

### Cache (`cache/`)

Contains data saved by the player:

- **Local (`cache/`)**:
  - playlists (`playlists/`)  
  - tags (`tags/`)  
  - tracks (`tracks/`)  
- **Network (`inet/`)**  
- **Shared cache (`shared/`)**

### Configuration (`config/`)

Contains files for external application configuration:

- hotkeys (`bindings/`)  
- logging (`log/`)  
- configuration file `settings.cfg`

---

## Internal structure: modules

From the inside, the application uses the following modules:

- **Spotify API Wrapper** — integration with Spotify (see corresponding documentation)  
- **SoundCloud API Wrapper** — integration with SoundCloud (see corresponding documentation)  
- **Deezer API Wrapper** — integration with Deezer (see corresponding documentation)  
- **VST‑3 Host** — support for VST plugins (see corresponding documentation)  
- **DWM API** — integration with Desktop Window Manager  
- **Mizuka Std Utils** — standard utilities (see corresponding documentation)  
- **TempoShifter** — audio tempo adjustment

---

<div class="note">

**Version:** 1.1.0  |  **Author:** Rediska4445

</div>