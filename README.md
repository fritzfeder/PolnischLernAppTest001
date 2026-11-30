# 🇵🇱🌍 Multi-Sprachen Lern-App (Polnisch Pro)

Eine serverlose, datenschutzfreundliche **Single-File KI-Sprachlern-App** auf Basis von HTML5, CSS3 und Vanilla JavaScript. Speziell zugeschnitten auf das Lernen der **polnischen Sprache** (inkl. 7-Fälle-Detektiv, Verbaspekt-Vergleich & 3-Zeiten-Verb-Konjugator), aber ebenso flexibel nutzbar für **Englisch (UK/US), Swahili, Italienisch, Rumänisch, Spanisch und Französisch**.

---

## ✨ Hauptfunktionen

### 📖 KI-Lektionen & Interaktives Training
* **Individuelle Texte & Dialoge:** Generiert Lesetexte oder Dialoge zwischen zwei Personen auf den GER-Niveaus **A1, A2, B1 und B2** in wählbarer Länge.
* **Alltags-Szenario-Chips:** Schnellstart-Buttons für typische Situationen (z. B. *Zapiekanka & Pierogi*, *PKP-Fahrkarte*, *Apotheke*, *Basar*, *Amt/Urząd*) plus Zufallsgenerator.
* **Interaktive Übungen:**
  * Automatisch generiertes **Lückentext-Quiz** mit Sofort-Auswertung.
  * **Verständnisfragen & freie Schreibübung** mit direkter **KI-Korrektur** (Rechtschreibung, Grammatik & Verbesserungsvorschläge).
  * **Musterlösungen** inklusive deutscher Lautschrift.

### 🔄 Verb-Konjugator (Vergangenheit • Gegenwart • Zukunft)
* **Alle 6 Personen auf einen Blick:** Konjugiert Verben übersichtlich für *ja, ty, on/ona/ono, my, wy, oni/one* über **Vergangenheit, Gegenwart und Zukunft** (im Polnischen inkl. m./w.-Endungen und Aspekt-Hinweisen).
* **Doppelter Modus:** Zeigt automatisch ein zentrales Verb aus der aktuellen Lektion an und bietet zusätzlich ein **freies Suchfeld**, um jederzeit beliebige polnische oder deutsche Verben direkt nachzuschlagen.
* **Klick-Audio:** Jede einzelne konjugierte Form in der Tabelle lässt sich per Klick anhören.

### 🇵🇱 Polnisch-Spezial & Grammatik-Coach
* **7-Fälle-Detektiv (Kasus-Analyse):** Analysiert Schlüsselsätze aus dem Text, markiert die 7 polnischen Fälle farblich (*Nominativ bis Vokativ*), zeigt das polnische Fragewort (*Kogo? Czego?* etc.) und erklärt die genaue Grammatik-Regel dahinter.
* **Kasus-Endungs-Trainer:** Interaktive Übungen zum Einsetzen der richtigen Fall-Endung.
* **Verbaspekt-Vergleich:** Gegenüberstellung von **unvollendeten (*niedokonany*)** und **vollendeten (*dokonany*)** Verben samt hörbaren Beispielsätzen.
* **Grammatik-Coach:** Erklärt die passende Grammatikregel zum gewählten Niveau, warnt vor typischen Stolperfallen für Deutschsprachige und liefert 2 interaktive Umformungs-Drills.

### 🔊 Multi-Engine Audio & Aussprache
* **Einzelsatz- & Volltext-Wiedergabe:** Klicke auf einen einzelnen Satz, auf Beispielsätze oder auf die gesamte Lektion, um sie vorlesen zu lassen (inkl. Tempo- und Tonhöhen-Regler).
* **3 Audio-Stufen wählbar:**
  1. **Browser-Stimme** (kostenlos / 0 Tokens).
  2. **Google Cloud Text-to-Speech** (WaveNet & Neural2 HD-Stimmen).
  3. **ElevenLabs Multilingual v2** (natürliche HD-Stimmen, ideal auch für Polnisch und Swahili).

### ⭐ Vokabel-Merkliste, Karteikarten & Anki-Export
* Speichert ausgewählte Vokabeln inkl. deutscher Lautschrift lokal im Browser.
* **Interaktiver Karteikarten-Modus** zum Umdrehen und Anhören.
* **Anki-kompatibler CSV-Export & Import** (Tab-getrennt inkl. HTML-Formatierung und Sprach-Tags).

### 📊 Kosten-Transparenz & Verbindungs-Ampel
* **Verbindungs-Ampel:** Prüft auf Knopfdruck den Status von Gemini API, Google Cloud TTS, ElevenLabs und Browser-Audio.
* **Live-Modellauswahl & Token-Rechner:** Zeigt nach jeder Anfrage das verwendete KI-Modell, die verbrauchten Input/Output-Tokens sowie die geschätzten Kosten in US-Cent an.

---

## 🚀 Installation & Nutzung

Da die App komplett ohne Build-Tools oder Backend auskommt, gibt es zwei einfache Wege zur Nutzung:

1. **Lokal im Browser:**
   * Lade die Datei `index.html` herunter und öffne sie per Doppelklick in einem modernen Browser (Chrome, Edge, Safari, Firefox).
2. **Eigene Web-App über GitHub Pages:**
   * Aktiviere in den Repository-Einstellungen unter **Settings → Pages** den Branch `main` (`/root`).
   * Öffne den erzeugten `github.io`-Link auf dem PC oder Smartphone (über *„Zum Startbildschirm hinzufügen“* erscheint die App inkl. weiß-rotem **PL**-Icon).

### Benötigte API-Schlüssel
* **Pflicht:** Ein **Google Gemini API-Schlüssel** (erhältlich über [Google AI Studio](https://google.com)).
* **Optional:** Eigener **Google Cloud TTS Key** und/oder **ElevenLabs API Key** für HD-Stimmen.

---

## 🔒 Datenschutz & Sicherheit

* **100 % Client-Side:** Es gibt keinen eigenen Server, keine Datenbank und kein Tracking.
* **Lokale Speicherung:** Alle eingegebenen API-Schlüssel und gemerkten Vokabeln werden ausschließlich im `localStorage` deines eigenen Browsers gespeichert und verlassen dein Gerät nur direkt an die jeweiligen offiziellen API-Schnittstellen.

### 🔍 Code-Transparenz & Sicherheits-Check (Selbst prüfen)

Da die gesamte App aus einer einzigen, unverschlüsselten HTML-Datei (`index.html`) besteht, lässt sich der Umgang mit den eigenen API-Schlüsseln jederzeit direkt im Quelltext überprüfen:

1. **Lokale Speicherung (`localStorage`):**
   * Suche im Code nach `localStorage.setItem` und `localStorage.getItem` (in **Modul 5** und **Modul 6**).
   * Dort wird ersichtlich, dass die Schlüssel (`polnisch_app_key`, `google_tts_key`, `elevenlabs_app_key`) ausschließlich im lokalen Speicher des eigenen Browsers abgelegt und über **Löschen** (`localStorage.removeItem`) wieder restlos entfernt werden.
2. **Direkte API-Kommunikation (`fetch`):**
   * Suche im Code nach `fetch(` (in **Modul 5, 6 und 7**).
   * Sämtliche Netzwerkanfragen gehen direkt vom Browser an die offiziellen Hersteller-Endpunkte:
     * `https://googleapis.com` (Google Gemini)
     * `https://googleapis.com` (Google Cloud Text-to-Speech)
     * `https://elevenlabs.io` (ElevenLabs TTS)
   * Es existieren keinerlei Drittanbieter-Server, Analytics-Skripte oder externe Bibliotheken.

---
## 🔒 Datenschutz & Datenhaltung

- **100 % lokal:** Alle API-Schlüssel, gespeicherten Lektionen, Vokabeln und Einstellungen verbleiben ausschließlich im `localStorage` deines eigenen Browsers.
- **Direkte Kommunikation:** Anfragen werden ausschließlich direkt von deinem Browser an die offiziellen API-Endpunkte (Google / ElevenLabs) gesendet. Es gibt keinen Zwischenserver.

---

## 🛠️ Projektstruktur (Modulare Single-File-Architektur)

Der Quellcode innerhalb der `index.html` ist durch HTML-Kommentare (`<!-- === MODUL X START === -->`) übersichtlich gegliedert, sodass einzelne Funktionen leicht gewartet oder erweitert werden können:
- **Modul 1–5:** Grundlayout, CSS-Styling, Einstellungs-UI, Lese-/Grammatik-UI, Vokabel-/Karteikarten-UI und Polnisch-Spezialbereich.
- **Modul 6–11:** Sprachdaten, Audio-Engine, Gemini-API-Client, Prompt-Builder, Übungs-Checks und Anki-CSV-Sync.
- **Modul 12–13:** Offline-Zahlen-/Zeit-/Preis-Trainer (`0 Tokens`) sowie Verbindungs-Ampel & Cloud-TTS-Anbindung.
- **Modul 14 (14A & 14B):** Lektions-Archiv & Verlauf (`localStorage`-Chronik mit Wiederherstellung und Löschfunktion).
Verwende Code mit Vorsicht.
Möchtest du in der README.md noch einen kurzen Abschnitt für GitHub Pages ergänzen (wie man die App kostenlos online hostet, um sie ohne Datei-Kopieren auf PC und iPad gleichzeitig zu öffnen)?
KI-Antworten können Fehler enthalten. Weitere Informationen

---

## 📄 Lizenz

Dieses Projekt steht zur freien persönlichen Nutzung, Anpassung und Weiterentwicklung zur Verfügung.
