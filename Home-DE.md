# 🇩🇪 ModuleCalleridSearchCH — Dokumentation

Willkommen in der offiziellen Dokumentation des **ModuleCalleridSearchCH** für MikoPBX. Dieses Modul erweitert Ihre Telefonanlage um erweiterte CallerID-Suchfunktionen, flexible Kodierungs-Modi für verschiedene Telefontypen und professionelles Management von Callcenter-Abweisungen.

---

## 🔑 Hinweis zum tel.search.ch API-Key (Optional, aber empfohlen)
Für die reine Grundfunktion ist **nicht zwingend** sofort ein API-Key vorgeschrieben. Wenn Sie jedoch zusätzlich **die zugehörigen Adressen zu den Telefonnummern** abfragen möchten, wird ein API-Key von `tel.search.ch` benötigt. 
* **Kostenlos bei moderater Nutzung:** Sie können sich einen solchen API-Key direkt unter <a href="https://search.ch/tel/api/getkey" target="_blank">search.ch/tel/api/getkey</a> völlig kostenlos registrieren, sofern er im Rahmen einer moderaten Nutzung eingesetzt wird.
* Tragen Sie den Key anschließend einfach in den Modul-Einstellungen ein, um den vollen Funktionsumfang zu aktivieren.

---

## 📚 Inhaltsverzeichnis

* **[Kodierungs-Modi (Encoding Modes)](Encoding-Modes-DE)**  
  Erfahren Sie mehr über die 4 verfügbaren Modi zur Transliteration und Zeichensatz-Konvertierung (inkl. dem Standard-Modus für den DACH-Raum), um eine perfekte Kompatibilität mit all Ihren IP- und Analog-Telefonen zu gewährleisten.
  
* **[Ansagen bei Abweisung (Callcenter)](Callcenter-Ansagen-DE)**  
  Konfiguration und Auswahl von individuellen Audio-Ansagen (hochgeladen oder direkt im MikoPBX-UI aufgenommen) sowie Standard-Busy-Signalen für abgewiesene Anrufe.

---

## 🚀 Schnellstart & Übersicht

1. **Modul installieren:** Installieren Sie das Modul über die MikoPBX-Oberfläche.
2. **API-Key (optional) besorgen & hinterlegen:** Registrieren Sie sich bei Bedarf unter <a href="https://search.ch/tel/api/getkey" target="_blank">search.ch/tel/api/getkey</a> kostenlos für einen Key (für die Adressauflösung bei moderater Nutzung) und tragen Sie diesen in den Modul-Einstellungen ein.
3. **Kodierung wählen:** Passen Sie den *Encoding Mode* je nach eingesetzten Telefonmodellen in den Modul-Einstellungen an.
4. **Ansagen definieren:** Hinterlegen Sie optional einen spezifischen Abweisungs-Sound für Callcenter-Anrufe.

---
*👉 Zurück zur [Sprachauswahl (Home)](Home)*