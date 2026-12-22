# Ember Pharma

A Windows desktop app (Neutralino) for flight-simulator pharmaceutical flying: a medicines warehouse, deliveries to Ember Medical and Ember Air Ambulance bases, and contracts from pharmaceutical companies. Linked to [Ember Group Services](https://github.com/JRCZ97/Ember-Medical-Callout).

- **Download:** [`download/EmberPharma-Windows.zip`](download/EmberPharma-Windows.zip). Unzip and run `Ember Pharma.exe`.
- **Updates:** the app reads `update/update_manifest.json` from this repository and installs `update/resources.neu` when the version is newer (size and SHA-256 are checked).
- **Build:** `npm i -g @neutralinojs/neu`, bump `version` and `DISPLAYVER` in `app/neutralino.config.json`, add a CHANGELOG entry, then `scripts/build.sh "notes"` and commit `update/` and `download/`.

## The link with Ember Group Services

Both apps read and write `Documents/Ember Link`. Each app writes only its own file.

| File | Written by | Holds |
| --- | --- | --- |
| `egs-medical.json` | Ember Group Services | `bases` (stock as `[quantity, maximum]` per item), open `orders`, and `applied` (delivery ids already added to stock) |
| `ember-pharma.json` | Ember Pharma | the status of each order, and `deliveries` |

Item keys: `o2 rbc ffp txa pain arrest abx flu neo kit`. EGS applies each delivery id once.

The companies and places are real. Every flight, person and shipment is invented.
