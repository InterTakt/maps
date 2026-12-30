# InterTakt – Kartenpakete

Dieses Repository ist für versionierte, aufbereitete Kartenpakete des Verkehrssimulators InterTakt vorgesehen.

## Karten und Spiel

Kartenpakete sollen getrennt von Spielupdates bereitgestellt werden. Jedes Paket erhält einen geografischen Geltungsbereich, einen Datenstand, eine Formatversion und SHA-256-Prüfsummen. Eine veröffentlichte Kartenversion bleibt als Grundlage bestehender Spielstände nachvollziehbar. Die Quellen und etwaige weitere Lizenzhinweise werden pro Paket dokumentiert.

## OpenStreetMap

Die auf OpenStreetMap-Daten beruhenden Kartendaten unterliegen der [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). © [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright). Der Spielquellcode ist nicht Bestandteil dieses Kartenrepositorys.

## Veröffentlichungen

Der [Kartenkatalog v2](manifest-v2.json) enthält aktuell den verifizierten österreichischen OSM-Snapshot vom 29.12.2026: 245 verlustfrei komprimierte Kartenpakete (585.227.504 Byte), [veröffentlicht in maps-europe](https://github.com/InterTakt/maps-europe/releases/tag/karten-2026-12-29-at-merged-compact-01). Die Abdeckung der österreichischen Landesgrenze ist noch teilweise; nicht vollständig abgedeckte Quellrechtecke werden nicht als verfügbar angeboten. Der Katalog verweist auf einen festgeschriebenen, per SHA-256 geprüften Landesmanifest-Stand.
