# PET/CT Simulation - GitHub Upload Anleitung

## 📋 Schnellstart (3 Schritte)

### 1️⃣ GitHub Repository erstellen

1. Gehen Sie zu [github.com](https://github.com)
2. Klicken Sie auf **"+"** → **"New repository"**
3. Einstellungen:
   - **Repository name**: `pet-ct-simulation`
   - **Description**: `Interactive PET/CT medical imaging simulation`
   - **Public** ✓
   - **Add a README file** ✗ (haben wir schon)
   - Klicken Sie **"Create repository"**

### 2️⃣ Dateien hochladen

**Option A: Drag & Drop (Einfachste Methode)**

1. In Ihrem neuen Repository auf GitHub
2. Klicken Sie **"uploading an existing file"**
3. Ziehen Sie diese Dateien rein:
   ```
   ✓ pet_ct_simulation.html
   ✓ README.md
   ```
4. Klicken Sie **"Commit changes"**

**Option B: Git Command Line**

```bash
cd C:\Users\Public\pet-ct-github

git init
git add .
git commit -m "Initial commit: PET/CT Simulation"
git branch -M main
git remote add origin https://github.com/IHR-USERNAME/pet-ct-simulation.git
git push -u origin main
```

### 3️⃣ GitHub Pages aktivieren

1. In Ihrem Repository auf GitHub
2. Klicken Sie **"Settings"** (oben)
3. Scrollen Sie zu **"Pages"** (linke Seite)
4. Bei **"Source"** wählen Sie **"main"** branch
5. Klicken Sie **"Save"**
6. Warten Sie 1-2 Minuten
7. Ihre Simulation ist live unter:
   ```
   https://IHR-USERNAME.github.io/pet-ct-simulation/pet_ct_simulation.html
   ```

---

## 📁 Dateien in diesem Ordner

```
pet-ct-github/
├── pet_ct_simulation.html    # Die Hauptsimulation
├── README.md                  # Projektbeschreibung für GitHub
└── ANLEITUNG.md              # Diese Datei
```

---

## ✅ Nach dem Upload

### Ihren Link teilen:

**Für Bewerbungen:**
```
GitHub Repository: https://github.com/IHR-USERNAME/pet-ct-simulation
Live Demo: https://IHR-USERNAME.github.io/pet-ct-simulation/pet_ct_simulation.html
```

**Im Lebenslauf:**
```
PET/CT Simulation (JavaScript/HTML5)                    2025
• Interaktive medizinische Bildgebungssimulation
• Echtzeit-Visualisierung von PET- und CT-Scans
• Fusion von anatomischen und metabolischen Daten
• Live-Demo: github.io/IHR-USERNAME/pet-ct-simulation
```

**Im Anschreiben:**
```
"Zur Demonstration meiner Fähigkeiten in medizinischer Informatik 
habe ich eine interaktive PET/CT-Simulation entwickelt, die die 
Prinzipien der Positronen-Emissions-Tomographie visualisiert. 
Die Web-Anwendung ist unter [Link] verfügbar."
```

---

## 🎨 Optional: Screenshots hinzufügen

1. Öffnen Sie `pet_ct_simulation.html` im Browser
2. Injizieren Sie Tracer und fügen Sie Tumor hinzu
3. Machen Sie Screenshot (`Windows + Shift + S`)
4. Speichern Sie als `screenshots/pet-ct-overview.png`
5. Erstellen Sie Ordner `screenshots` in GitHub
6. Laden Sie Screenshot hoch
7. Passen Sie README.md an (Zeile 9)

---

## 🔧 Troubleshooting

**Problem: GitHub Pages zeigt nichts an**
- Lösung: Warten Sie 2-3 Minuten nach Aktivierung
- Überprüfen Sie den Branch (muss "main" sein)

**Problem: Simulation funktioniert nicht auf GitHub**
- Lösung: Alle Dateien sollten im Root-Verzeichnis sein
- Die HTML-Datei braucht keine externen Abhängigkeiten

**Problem: Git command nicht gefunden**
- Lösung: Verwenden Sie "Drag & Drop" Upload (Option A)
- Oder installieren Sie Git: https://git-scm.com/download/win

---

## 📞 Bereit zum Upload!

Alle Dateien sind in diesem Ordner bereit:
```
C:\Users\Public\pet-ct-github\
```

**Nächster Schritt:**
1. Öffnen Sie GitHub in Ihrem Browser
2. Erstellen Sie neues Repository
3. Laden Sie die Dateien hoch
4. Aktivieren Sie GitHub Pages
5. Fertig! 🎉

---

**Viel Erfolg mit Ihrer Bewerbung! 🍀**
