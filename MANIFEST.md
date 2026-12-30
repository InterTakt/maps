# Kartenmanifest v1

Der Client sucht künftig bei fehlender lokaler Abdeckung nach `manifest-v1.json`. Das Manifest wird erst eingerichtet, wenn die zugehörigen Release-Dateien tatsächlich veröffentlicht und geprüft sind. Derzeit sind noch keine Karten-Assets verfügbar.

## Format

- `version`: 1; `kartenformat`: 1.
- `veroeffentlicht`: erst nach Prüfung der Release-Dateien `true`.
- `pakete`: Einträge mit `file`, `bytes`, `sha256`, `bbox` (West/Süd/Ost/Nord in WGS84), `snapshot` (`parent_sha256`, `zeitstand`), `releaseTag`, `compiled`, `lizenz`, `quelle`, `land` (ISO 3166-1 alpha-2, z. B. AT), `kontinent` (EU, AS, AF, NA, SA, OC, AN); für kompilierte Startpakete zusätzlich `name`, `start`.
- Assets werden als Dateien des jeweils bezeichneten GitHub Releases in diesem Repository bereitgestellt. Kein persönliches Zugriffstoken für öffentliche Kartendaten.
- Karten-Snapshots bleiben für vorhandene Spielstände verfügbar; Daten und Quellenangaben werden zusammen versioniert.

## Lizenz

© [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright), [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Die maschinenlesbaren abgeleiteten Kartendaten werden unter dieser Lizenz verfügbar gemacht. Quellen und Zeitstände werden pro Release dokumentiert. Nicht geprüfte, gemischte oder private Datensätze werden nicht veröffentlicht.
 
## Länder und Weltindex

Die erste Fassung unterstützt die Auswahl vorhandener Länder, Kontinente und aller verfügbaren Pakete. Teilabdeckung wird ausdrücklich gekennzeichnet. Bei großen Beständen wird dieses Repository zum Weltindex mit verifizierten Unterkatalogen für Kontinente und Länder erweitert; große Binärdateien gehören in einzelne Releases, nicht in den Git-Verlauf. Die tatsächlich vollständige Landesabdeckung muss vor einer entsprechenden Kennzeichnung geografisch geprüft sein.

### Hierarchischer Weltindex (v1)

`laender` ist optional im globalen Manifest. Jeder veröffentlichte Ländereintrag enthält ISO-`land`, `kontinent`, das passende `repo` (z. B. `maps-europe`), `ref` (exakter 40-stelliger Commit-SHA), `path` (`laender/AT/manifest-v1.json`), `sha256` und `bytes` des Länderkatalogs, `datenBytes`, `anzahl`, geografische `bbox` sowie `abdeckung` (`teilweise` oder `vollstaendig`). Der Client lädt die verifizierten Unterkataloge nur nach Auswahl bzw. für relevante geografische Gebiete und speichert sie offline. Ein Länderindex enthält `version`, `kartenformat`, `veroeffentlicht`, `pakete` und die vorstehenden Paketmetadaten. Bei sehr großen Ländern werden später Regionalunterkataloge erforderlich.

Die GitHub-Release-Dateien werden pro Kontinent veröffentlicht. Die Aktivierung des Weltindex erfolgt erst nach bestätigter Existenz und Prüfsumme sämtlicher referenzierter Release-Assets. Der Spielquellcode bleibt privat.
