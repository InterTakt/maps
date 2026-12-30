# Kartenmanifest v1

Der Client sucht künftig bei fehlender lokaler Abdeckung nach `manifest-v1.json`. Das Manifest wird erst eingerichtet, wenn die zugehörigen Release-Dateien tatsächlich veröffentlicht und geprüft sind. Derzeit sind noch keine Karten-Assets verfügbar.

## Format

- `version`: 1; `kartenformat`: 1.
- `veroeffentlicht`: erst nach Prüfung der Release-Dateien `true`.
- `pakete`: Einträge mit `file`, `bytes`, `sha256`, `bbox` (West/Süd/Ost/Nord in WGS84), `snapshot` (`parent_sha256`, `zeitstand`), `releaseTag`, `compiled`, `lizenz`, `quelle`; für kompilierte Startpakete zusätzlich `name`, `start`.
- Assets werden als Dateien des jeweils bezeichneten GitHub Releases in diesem Repository bereitgestellt. Kein persönliches Zugriffstoken für öffentliche Kartendaten.
- Karten-Snapshots bleiben für vorhandene Spielstände verfügbar; Daten und Quellenangaben werden zusammen versioniert.

## Lizenz

© [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright), [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Die maschinenlesbaren abgeleiteten Kartendaten werden unter dieser Lizenz verfügbar gemacht. Quellen und Zeitstände werden pro Release dokumentiert. Nicht geprüfte, gemischte oder private Datensätze werden nicht veröffentlicht.
