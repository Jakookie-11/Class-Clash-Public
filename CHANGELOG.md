# Class Clash – Version 0.8.0.1

**Veröffentlichungsdatum:** 30.12.2026

## Verbesserungen

- **Versionsprüfung überarbeitet:** Die Versionsprüfung wurde vereinfacht und strukturell verbessert. Die aktuelle Version wird nun direkt mit den Informationen aus `latest.json` verglichen.
- **Mindestversion wird immer geprüft:** Die Mindestversion wird unabhängig davon überprüft, ob eine neuere Version verfügbar ist. Versionen unterhalb der festgelegten Mindestversion können das Spiel nicht mehr starten.
- **Bereinigung der Versionsangaben:** Versionsangaben werden vor dem Vergleich von überflüssigen Leerzeichen und Zeilenumbrüchen bereinigt.
- **Fehlerbehandlung verbessert:** Fehler beim Laden der Versionsinformationen und ungültige Versionsangaben werden abgefangen, um fehlerhafte Versionsprüfungen zu vermeiden.