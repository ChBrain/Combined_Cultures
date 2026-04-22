# Migration Plan: Combined_Cultures

## Source
`C:\Code\KAIWorlds\combined_culture\` (124 files, flat)

## Target
New standalone repo: `ChBrain/Combined_Cultures`
Local: `C:\Code\Combined_Cultures`

---

## Target Structure

```
Combined_Cultures/
├── engine/
│   ├── instructions.md
│   ├── stack.md
│   ├── process_combine_cultures.md
│   ├── process_world_is_spinning.md
│   └── work_boundary_worker.md
├── bundeslaender/
│   ├── bavarian/
│   ├── berlin/
│   ├── brandenburg/
│   ├── bremen/
│   ├── bw/
│   ├── hamburg/
│   ├── hesse/
│   ├── lower_saxony/
│   ├── mv/
│   ├── nrw/
│   ├── rlp/
│   ├── saarland/
│   ├── sa/
│   ├── saxon/
│   ├── schleswig_holstein/
│   └── thuringian/
├── diaspora/
│   └── persona_hanne.md
├── .github/workflows/
│   ├── build-pdfs.yml
│   ├── build-zips.yml
│   └── sync-to-drive.yml
├── LICENSE
├── README.md
└── REFERENCES.md
```

Each `bundeslaender/<bl>/` contains:
- `piece_<name>.md`
- `place_<city>.md`
- `position.md`
- `dialect_<name>.md` (one or more)
- `persona_<name>.md` (one or more)

---

## File Naming Rules

| Source | Target |
|---|---|
| `culture_german_<bl>_piece_<name>.md` | `bundeslaender/<bl>/piece_<name>.md` |
| `culture_german_<bl>_place_<city>.md` | `bundeslaender/<bl>/place_<city>.md` |
| `culture_german_<bl>_position.md` | `bundeslaender/<bl>/position.md` |
| `culture_dialect_<name>.md` | `bundeslaender/<bl>/dialect_<name>.md` |
| `persona_<name>.md` | `bundeslaender/<bl>/persona_<name>.md` |
| `instructions.md` | `engine/instructions.md` |
| `stack.md` | `engine/stack.md` |
| `process_*.md` | `engine/process_*.md` |
| `work_*.md` | `engine/work_*.md` |

---

## Bundesland Assignments

### bavarian/
- piece: `mia_san_mia` - place: `munich` - position
- Dialekte: `muenchnerisch`, `oberbairisch`, `niederbairisch`, `oberpfaelzisch`, `fraenkisch`
- Personas: alois (Waldmünchen), hildegard (Nürnberg), rosa (Passau), sepp (Miesbach), veronika (München)

### berlin/
- piece: `cobblestone_line` - place: `berlin` - position
- Dialekte: `berlinisch`
- Personas: miriam (Neukölln), volker (Berlin)

### brandenburg/
- piece: `mark` - place: `potsdam` - position
- Dialekte: `maerkisch`
- Personas: elke (Wiesenburg), uwe (Potsdam)

### bremen/
- piece: `roland` - place: `bremen` - position
- Dialekte: `bremisch`
- Personas: anke (Bremerhaven), roland_b (Bremen)

### bw/
- piece: `schaffe_schaffe` - place: `stuttgart` - position
- Dialekte: `schwaebisch`, `alemannisch`
- Personas: felix (Stuttgart), gertraud (Friedrichshafen)

### hamburg/
- piece: `ehrbare_kaufmann` - place: `hamburg` - position
- Dialekte: `missingsch`
- Personas: friederike (Hamburg), konrad (Hamburg), lisbeth (Hamburg)

### hesse/
- piece: `airport` - place: `frankfurt` - position
- Dialekte: `hessisch`, `frankfurterisch`
- Personas: marlies (Frankfurt), nadine (Frankfurt), stefan (Frankfurt)

### lower_saxony/
- piece: `sturmfest` - place: `hanover` - position
- Dialekte: `nordniedersaechsisch`, `ostfaelisch`
- Personas: greta (Lüneburg), kurt (Wolfsburg)

### mv/
- piece: `empty_villages` - place: `rostock` - position
- Dialekte: `mecklenburgisch`, `vorpommersch`
- Personas: ines (Hiddensee), steffen (Rostock)

### nrw/
- piece: `last_lump_coal` - place: `essen` - position
- Dialekte: `ruhrdeutsch`, `ripuarisch`
- Personas: dieter (Dortmund), jakob (Meckenheim), mareike (Köln), petra (Gelsenkirchen), werner (Dortmund)

### rlp/
- piece: `moselle` - place: `mainz` - position
- Dialekte: `pfaelzisch`, `moselfraenkisch`
- Personas: renate (Koblenz), tobias (Neustadt a.d. Weinstraße)

### saarland/
- piece: `kleine_wiedervereinigung` - place: `saarbruecken` - position
- Dialekte: `saarlaendisch`
- Personas: claudine (Saarlouis), markus (Völklingen)

### sa/
- piece: `theses` - place: `wittenberg` - position
- Dialekte: `anhaltinisch`
- Personas: monika (Wittenberg), ralf (Quedlinburg)

### saxon/
- piece: `monday_demonstration` - place: `leipzig` - position
- Dialekte: `saechsisch`, `erzgebirgisch`
- Personas: gregor (Leipzig), jana (Annaberg-Buchholz), katja (Dresden)

### schleswig_holstein/
- piece: `doppeleiche` - place: `kiel` - position
- Dialekte: `schleswigsch`
- Personas: lena (Husum), sven (Schleswig-Holstein)

### thuringian/
- piece: `ettersberg` - place: `weimar` - position
- Dialekte: `thueringisch`
- Personas: bernhard (Weimar), luise (Buchenwald)

---

## Dialect Placement Decisions

| Dialekt | Bundesland | Begründung |
|---|---|---|
| fraenkisch | bavarian | Franken = Bayern |
| maerkisch | brandenburg | Mark Brandenburg |
| alemannisch | bw | Hauptverbreitung BW |
| moselfraenkisch | rlp | Hauptverbreitung Mosel/RLP |

---

## Diaspora
- `diaspora/persona_hanne.md` - Sønderborg (DK), Deutsche Minderheit - kein Bundesland

---

## Steps

1. GitHub-Repo `ChBrain/Combined_Cultures` erstellen (public)
2. Lokal klonen nach `C:\Code\Combined_Cultures`
3. Ordnerstruktur anlegen
4. 124 Dateien migrieren + umbenennen
5. Workflows aus Cultures kopieren + auf `bundeslaender/` anpassen
6. `KAIWorlds/combined_culture/` in separatem PR entfernen
7. Release `v0.1.0`

---

*migration_plan.md*
*2026-04-22*
