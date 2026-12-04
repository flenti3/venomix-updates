# Venomix Updates

Hier liegen nur die **öffentlichen Dateien** der Venomix-Konsole. Der eigentliche Quellcode und die Gehäuse-Dateien sind privat.

An jedem Release hängen:

- `manifest.json`, `manifest.json.sig`, `venomix-<version>.tar.gz`: das signierte Update. Die Konsolen fragen alle 6 Stunden `https://github.com/flenti3/venomix-updates/releases/latest/download/manifest.json` ab und installieren nur Updates mit gültiger Signatur.
- `llama-server-arm64.tar.gz`: Programm für den KI-Begleiter Vex, wird bei Bedarf geladen.
- `kerne-quellcode.tar.gz`, `pakete-<version>.tsv`, `quellcode-*.tar.part*`: Quellcode der enthaltenen Open-Source-Programme (GPL und andere) und die Liste aller Pakete im Image.

Die Releases legt der Workflow im privaten Haupt-Repo automatisch an. Hier bitte nichts von Hand löschen: Releases mit Quellcode müssen mindestens drei Jahre nach dem letzten Verkauf der jeweiligen Version erreichbar bleiben.
