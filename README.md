# INKlusion Tattoo - Demo Website

## 📁 Projektstruktur

```
INKlusion Tattoo/
├── index.html          # Hauptseite
├── styles.css          # Stylesheet
├── script.js           # JavaScript Funktionen
├── images/             # Ordner für Bilder (leer - Platzhalter)
└── README.md           # Diese Datei
```

## 🎨 Features

- **Responsive Design**: Optimiert für Desktop, Tablet und Smartphone
- **Dunkles, edles Theme**: Schwarz/Anthrazit mit Rot und Gold Akzenten
- **Moderne Typografie**: Playfair Display + Poppins
- **Interaktive Elemente**:
  - Fixierte Navigation mit Burger-Menü
  - Parallax-Effekt im Hero-Bereich
  - Galerie mit Filter-Funktion
  - FAQ-Accordion
  - Künstler-Karussell
  - Lightbox für Bildansicht
  - Kontaktformular
- **Scroll-Animationen**: Sanfte Übergänge zwischen Sektionen

## 🚀 Installation

1. Öffne die Dateien in deinem Code-Editor
2. Starte einen lokalen Server oder öffne `index.html` direkt im Browser

### Mit VS Code Live Server:
1. Installiere die "Live Server" Extension
2. Rechtsklick auf `index.html` → "Open with Live Server"

### Mit Python:
```bash
cd "INKlusion Tattoo"
python -m http.server 8000
```
Dann öffne: http://localhost:8000

## 📝 Anpassungen

### Bilder ersetzen
Suche im Code nach Kommentaren wie:
- `/* Hier Hintergrund-Video oder -Bild einsetzen */`
- `/* Hier Bild des Gründers/Studios einsetzen */`
- `/* Hier Tattoo-Bilder einsetzen */`
- `/* Hier Künstler-Fotos einsetzen */`

### Kontaktdaten aktualisieren
In `index.html`:
- Telefonnummer
- WhatsApp-Link
- Öffnungszeiten
- Google Maps Embed-Code

### Farben anpassen
In `styles.css` unter `:root`:
```css
--color-gold: #d4af37;
--color-red: #c41e3a;
```

## 📱 Responsive Breakpoints

- Desktop: > 992px
- Tablet: 768px - 992px
- Smartphone: < 768px

## 🔗 Links

- **Instagram**: https://www.instagram.com/inklusion_tattoo/
- **Adresse**: Josef-Schuchardt-Str. 12, 36151 Burghaun

## ✨ Entwickelt für INKlusion Tattoo

Made with ❤️ in Burghaun bei Fulda
