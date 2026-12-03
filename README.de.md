# SASD Disk Scout

**Schnelle, zuverlässige und automatisierbare Speicherplatzanalyse.**

[English](README.md) | [Entwicklungsvertrag](DEVELOPMENT-CONTRACT.md) | [Roadmap](ROADMAP.md)

> Entwicklungsstand: Initialisierung. Noch kein ausführbares Programm, keine freigegebene Version und keine qualifizierte Plattform. Die folgenden Beispiele sind geplante Funktionen.

Disk Scout soll Administratoren helfen, große Dateien in vollständigen Verzeichnisbäumen zu finden. Während ls -la primär Verzeichnisinhalte anzeigt und du den Speicherverbrauch berechnet, soll Disk Scout eine globale Rangliste mit klaren Filtern, Fehlerstatus und später maschinenlesbaren Ergebnissen bieten.

## Erste Version (geplant)

```sh
diskscout /var --top 10
diskscout /home --min-size 100MiB --top 20
diskscout . --min-size 1GiB
```

Standardmäßig sollen die 20 größten passenden regulären Dateien ausgegeben werden. Versteckte Dateien werden berücksichtigt. Symbolischen Links wird nicht absichtlich gefolgt; Inhalte werden nicht geöffnet, Dateien nicht gelöscht oder verändert. Maßgeblich ist zunächst die logische Dateigröße, nicht der physisch belegte Speicherplatz. Mehrere Hardlink-Pfade können dieselbe Datei repräsentieren. Dateisystemgrenzen werden in der ersten Version nicht beschränkt. Ein laufender Scan liefert keine atomare Momentaufnahme; Zugriffsfehler müssen zu einem erkennbar unvollständigen Ergebnis führen.

Spätere Ideen sind Altersfilter, Verzeichnisstatistiken, JSON/CSV, tatsächliche Blockbelegung, Snapshot-Vergleich, Duplikaterkennung und Monitoring. Sie sind keine Freigabe zur Implementierung.

## Entwicklung

Vorgeschlagen sind C++20, CMake und Linux als erste Zielplattform. Build und Tests sind noch nicht implementiert. Die englischen Spezifikationen sind die maßgebliche technische Referenz: [Anforderungen](REQUIREMENTS.md), [Architektur](ARCHITECTURE.md), [CLI](docs/CLI.md), [Testplan](docs/TEST-PLAN.md). Der [Projektstatus](PROJECT-STATUS.md) unterscheidet Entwürfe von nachgewiesenen Ergebnissen.

Das Projekt ist ein vorgeschlagener R1-Pilot des SASD Rapid Development Standard. Die vollständige Dokumentation dient der späteren eigenständigen Weiterführung, nicht der automatischen Ausweitung des ersten Entwicklungsauftrags.

Lizenz: MIT ([LICENSE](LICENSE)).
