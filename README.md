# PatientenManager (Java)

## Überblick
Eine konsolenbasierte Java-Anwendung zur Verwaltung von Krankenhauspatienten. Das Projekt demonstriert zentrale Konzepte der objektorientierten Programmierung (OOP) wie **Vererbung**, **Polymorphie**, **Methodenüberschreibung (`@Override`)** und **Typprüfung (`instanceof`)**.

## Entwickelt mit
* **Sprache:** Java (mit moderner `switch`-Expression-Syntax, ab Java 14)
* **I/O:** `java.util.Scanner` (Konsolen-Interface)

## Klassenstruktur
* **`Patient` (Oberklasse):** Speichert allgemeine Attribute (`vorname`, `nachname`, `geschlecht`, `alter`, `istVegetarisch`) und bietet die Basis-Methode `anzeigen()`.
* **`Intensivpatient` (Unterklasse):** Erweitert `Patient` um eine Dringlichkeitsstufe (`1 = hoch`, `2 = mittel`, `3 = niedrig`) inkl. `setDringlichkeit()`.
* **`Stationaerpatient` (Unterklasse):** Repräsentiert stationäre Patienten und überschreibt `anzeigen()`.
* **`PatientenManager` (Hauptklasse):** Verwaltet die Patienten in einem Array (`Patient[100]`) und steuert das interaktive Konsolenmenü.

## Funktionen
1. **Patient hinzufügen:** Erfasst Stammdaten und legt wahlweise einen `Intensivpatient` oder `Stationaerpatient` an.
2. **Alle Patienten anzeigen:** Gibt alle gespeicherten Einträge polymorph über `anzeigen()` aus.
3. **Dringlichkeit anpassen:** Prüft per `instanceof`, ob der ausgewählte Eintrag ein `Intensivpatient` ist, und aktualisiert dessen Priorität.
4. **Beenden:** Beendet die Anwendung sauber.
