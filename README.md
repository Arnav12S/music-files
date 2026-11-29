# In-Store Music Library — Public Domain / CC0

About **45 hours** (657 tracks) of copyright-free **instrumental** background music for US perfume outlets.
Every track is either dedicated to the public domain under **CC0 1.0**, marked **Public Domain**, or is a
**US Government work** (US military band recordings). None of it is copyrighted, so playing it in a store needs
no recurring license from ASCAP, BMI, SESAC or GMR.

## The music

| Folder | Tracks | Hours | Size | Style |
|---|---:|---:|---:|---|
| `01 Ambient & Downtempo/` | 120 | 8.0 | 1.1 GB | Airy, unobtrusive soundscapes for luxury and niche fragrance counters |
| `02 Chill House & Lounge/` | 205 | 10.7 | 1.5 GB | Smooth lounge, chill-out, light jazz and lo-fi grooves for daytime traffic |
| `03 Solo Piano/` | 167 | 12.3 | 1.2 GB | Chopin (complete Musopen collection), Bach *Goldberg Variations*, Schubert sonatas, modern piano |
| `04 Classical/` | 129 | 11.7 | 1.6 GB | String quartets and gentle orchestral works: Mozart, Brahms, Dvořák, Mendelssohn, Grieg, Smetana |
| `05 Christmas/` | 36 | 2.1 | 0.26 GB | Instrumental carols and holiday tracks, including US Navy Band and US Marine Band recordings |

**Even volume:** every track has been loudness-normalized to the same level (−18 LUFS, peaks capped at −1.5 dBTP,
EBU R128 two-pass), so a quiet Chopin nocturne and a lo-fi groove play at the same perceived volume with no need to adjust the knob.
Files are 320 kbps MP3 at each recording's original sample rate, tagged with artist, title, and license URL. The library totals about 5.7 GB.

### Getting the files onto a store's player
The repository is large, so GitHub's green **Code → Download ZIP** button may fail. Use one of these instead:
- **GitHub Desktop** (simplest): *File → Clone repository*, then pick this repo.
- **Command line:** `git clone https://github.com/Arnav12S/music-files.git`
- **One folder only:** open the folder on github.com and download its files individually.

Then open any playlist in `playlists/` with VLC, Windows Media Player, foobar2000 or similar.
`00 All Day Mix (no Christmas).m3u` is a shuffled mix of folders 01–04 (about 43 hours).

## What's in this repository

| Path | Contents |
|---|---|
| `01 …` to `05 …` | The MP3s, one folder per style |
| `playlists/` | M3U playlists for each folder plus the all-day mix |
| `catalog/tracks.csv` | Every track: folder, file name, artist, title, length, source, **track page URL (license proof)**, license, date the license was checked |
| `license-proof/License-Record.pdf` | Printable license record listing every track and its proof URL. Keep a copy at each outlet |

## Sources

| Source | What was used | License |
|---|---|---|
| [Free Music Archive](https://freemusicarchive.org) | 431 instrumental tracks (ambient, chill-out, lounge, lo-fi, piano, classical, Christmas) | CC0 1.0 or Public Domain Mark. Each track page was checked individually; 10 tracks that the search filter listed as public domain but whose pages showed another license were **excluded** |
| [Internet Archive: Musopen Complete Chopin Collection](https://archive.org/details/musopen-chopin) | Nocturnes, waltzes, mazurkas, ballades, impromptus, preludes and more | CC0 1.0 |
| [Internet Archive: Musopen Kickstarter Recordings](https://archive.org/details/MusopenKickstarterRecordings) | Orchestral works, string quartets, *Goldberg Variations*, Schubert piano sonatas | CC0 1.0 |
| Internet Archive: US Navy Band and US Marine Band | Christmas and holiday band recordings (instrumental only; a choral *Greensleeves* was left out) | US Government work, public domain under 17 U.S.C. § 105 |
| [Free-Stock-Music.com](https://www.free-stock-music.com) | 2 tracks (*Horizons*, *Rising Dawn*) | CC0 1.0 |

**Chosic** (from the original source list) is behind a bot-blocking page, so nothing was downloaded from it.
**FreePD** has shut down.

### What was filtered out
To suit a perfume boutique, tracks were left out if they were tagged experimental, improv, noise, chiptune,
horror or Halloween, or rock, or had titles with dark themes. Tracks under 90 seconds or over 15 minutes were also
left out (except a few short Chopin pieces). Dramatic classical pieces such as funeral marches, Tchaikovsky's
*Pathétique*, *In the Hall of the Mountain King* and the *Tragic Overture* were not included.

## Compliance checklist for each outlet

- **Keep proof on site.** Print `License-Record.pdf` and keep it with the music player. Each row links to the track's
  license page.
- **Play only these files.** Don't mix in Spotify, Apple Music or standard YouTube, whose terms don't allow
  public performance in a store.
- **Adding tracks later?** Check that the track's own page says CC0 or Public Domain, not just the site's search filter,
  and add it to `catalog/tracks.csv`.

> This library and license record are provided for reference and are not legal advice.
