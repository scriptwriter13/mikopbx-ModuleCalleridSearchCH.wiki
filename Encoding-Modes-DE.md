# 🇩🇪 Kodierungs-Modi (Encoding Modes)

Um eine reibungslose Anzeige des Anrufernamens (CallerID) auf den unterschiedlichsten IP-, Digital- und Analog-Telefonen zu garantieren, unterstützt das Modul vier verschiedene Kodierungs- und Transliterations-Modi. 

Sie können den passenden Modus direkt in den Modul-Einstellungen über ein exklusives Dropdown-Menü auswählen.

---

## ⚙️ Die verfügbaren Modi im Detail

* **Standard (UTF-8 / DE)** (`none`)  
  * *Beschreibung:* Überträgt Zeichen unverändert im Standard-UTF-8-Format. 
  * *Empfehlung:* Perfekt geeignet für moderne IP-Telefone, SIP-Applikationen und Umgebungen, die Unicode- und Sonderzeichen (Umlaute wie Ä, Ö, Ü) nativ ohne Konvertierung verarbeiten können.

* **Sonderzeichen umkodieren / Transliteration** (`ascii`)  
  * *Beschreibung:* Wandelt Umlaute und Sonderzeichen automatisch in standardkonforme ASCII-Äquivalente um (z. B. `ö` -> `oe`, `ä` -> `ae`, `ü` -> `ue`).  
  * *Empfehlung:* Ideal für ältere IP-Telefone oder SIP-Gegenstellen, die bei UTF-8-Sonderzeichen Darstellungsprobleme oder Fragezeichen zeigen.

* **Schweizer ISO-646-CH erzwingen** (`iso646ch`)  
  * *Beschreibung:* Erzwingt die historische Schweizer Zeichenkodierung nach ISO-646-CH.  
  * *Empfehlung:* Speziell für ältere Schweizer Telekommunikations-Infrastrukturen, Legacy-Telefonanlagen und analoge/digitale Endgeräte, die diesen spezifischen Zeichensatz zwingend voraussetzen.

* **ISO-8859-1 (Latin-1)** (`iso88591`)  
  * *Beschreibung:* Nutzt die klassische Westeuropa-Kodierung (ISO-8859-1).  
  * *Empfehlung:* Empfohlen für ältere digitale Systemtelefone, bestimmte ältere Hardphone-Modelle und klassische PBX-Schnittstellen.

---

## 💡 Tipp zur Auswahl
Wenn Sie moderne IP-Telefone im Einsatz haben, ist der **Standard (UTF-8 / DE)** die beste Wahl. Sollten bei bestimmten Endgeräten komische Sonderzeichen oder abgeschnittene Namen auftauchen, wechseln Sie einfach auf **Sonderzeichen umkodieren (`ascii`)** oder den entsprechenden Legacy-Modus.

---
*👉 Zurück zur [Startseite (DE)](Home-DE)*