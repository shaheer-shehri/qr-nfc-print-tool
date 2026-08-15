# QR / NFC Review Print Tool

Turns a shipping CSV into print-ready PDFs for QR and NFC review cards — each
one carrying a spot-white (`Spot_Weiss`) overprint channel the print shop's RIP
needs, with the customer's Google review QR composited into the exact window
measured on the template.

## The problem

The client is a print shop producing personalised "leave us a review" cards.
Every incoming order names a business, a card design and a language, and the
finished artwork needs the right QR code sitting in the right place on the right
template — then exported so the printer's RIP knows which areas take white ink.

Doing this by hand is: read the order note, find the business on Google, get its
review link, generate a QR, open the correct one of 60 template files, place the
QR, export with the spot channel set up correctly. Per order. The tool takes the
CSV and produces the finished PDFs.

## How it works

```
CSV order ─▶ parse note fields ─▶ decode SKU into a variant
                    │                      │
                    ▼                      ▼
            review link or          template PNG
            business name           (LANG/SHAPE/COLOUR/SIZE)
                    │                      │
                    ▼                      │
          Google Places lookup             │
          (when only a name is given)      │
                    │                      │
                    └──────▶ QR ──────────▶ composite ─▶ Spot_Weiss PDF
```

1. **Parse** the order CSV, pulling labelled fields out of the free-text item
   note (language, company name, review link)
2. **Decode** the SKU plus note into a variant — language, shape, colour, size —
   which resolves to one of 60 template PNGs
3. **Resolve the review link** — canonicalise what the customer supplied, or
   look the business up through Google Places when they only gave a name
4. **Generate and composite** the QR into the window measured for that template
5. **Export** a PDF with a `/Separation /Spot_Weiss` channel and overprint
   `ExtGState`

### Design notes

- **The PNG alpha channel *is* the spot-white mask.** Rather than maintaining a
  separate mask asset per template, the transparency already present in each
  design is what drives the white plate. That collapsed 60 templates × 2 assets
  back down to 60.
- **QR box coordinates are fractional and measured.** Stored per variant in
  `config.json`, cross-checked against finished physical samples, so they hold
  across the A5/A6 size variants rather than being pixel offsets per file.
- **100% white behind the QR**, always — a QR printed over a dark or
  transparent card is unscannable, so the composite forces an opaque backing
  regardless of the template's colourway.
- **Core library is UI-independent.** Everything in `qrnfc/` is headless and
  testable; the Tkinter front end plugs into `pipeline.py` through callbacks.
  The batch path was validated end-to-end without ever opening a window.
- **Config lives in a synced folder, not the bundle.** Templates, label
  dictionary and variant definitions sit in a shared app-data folder so the
  client can add a template or fix a translation without a new build.

## Structure

```
qrnfc/                 # core library (UI-independent, testable)
  models.py            # Order / Variant / LinkSource
  labels.py            # multilingual label dictionary (DE/FR verified)
  csv_parser.py        # CSV -> Order, extract labelled note fields
  variants.py          # SKU + note -> Variant; resolve template PNG
  review_link.py       # validate / canonicalise Google review links
  places.py            # Google Places lookup (needs API key)
  qr.py                # QR generation + composite onto template
  pdf_export.py        # assemble Spot_Weiss overprint PDF (pikepdf)
  config.py            # load shared config from app-data folder
  settings_store.py    # per-machine local settings (folder + API key)
  pipeline.py          # orchestration (headless; UI plugs in via callbacks)
ui/app.py              # Tkinter front end
config_sample/         # example config.json files
samples/               # synthetic example order CSV
```

## App-data folder

```
<app-data>/
  config/{labels.json, variants.json, settings.json}
  templates/<LANG>/<LANG>_<SHAPE>_<COLOUR>_<SIZE>_*.png
  output/
```

Copy `config_sample/*` into `<app-data>/config/`, and place your card template
PNGs into `<app-data>/templates/` under the naming scheme above. A Google Places
API key goes in `settings.json`.

## Run

```bash
pip install -r requirements.txt
python -m ui.app
```

`samples/parcels-sample.csv` shows the expected CSV shape — semicolon-delimited,
with the order details carried in the `item_note` field.

## Build

`build_windows.ps1` and `build_macos.sh` drive PyInstaller via
`NFCPrintTool.spec`; `.github/workflows/` builds the macOS app on a runner.
See [PACKAGING.md](PACKAGING.md).

## Stack

Pillow, qrcode, pikepdf, Google Places API, Tkinter, PyInstaller, GitHub Actions.

---

*Portfolio copy of delivered client work. The client's 60 print templates, order
CSVs and RIP proofs are not included — the sample CSV is synthetic and you supply
your own templates. Part of my [automation
portfolio](https://github.com/shaheer-shehri/automation-portfolio).*