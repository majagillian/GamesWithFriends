# 🍷🍴🎲 Dinner with Friends

Eine Web-App für euren Abend mit Freunden. Gäste melden sich mit Namen an (Gast oder Gastgeber), starten Spiele und bekommen bei jeder neuen Runde eine Benachrichtigung. Die Punkte werden den ganzen Abend über gesammelt.

## Spiele

| Spiel | Ablauf | Punkte |
|---|---|---|
| ❓ Zufallsfrage | Die App lost eine Person aus (wer schon dran war, seltener) und stellt ihr eine Frage. Geantwortet wird **laut**, am Handy nur „beantwortet“ tippen | Gastgeber/Moderator kann +1 Applaus-Punkt vergeben |
| 🧠 Quiz-Duell | 5 anspruchsvolle Fragen aus 5 verschiedenen Kategorien, allein oder gegeneinander | 1 pro richtige Antwort |
| 🎭 Scharade | 2 zufällige Teams, 5 Runden à 2 Begriffe. Erlaubte Darstellungsarten (Pantomime, Beschreiben, Malen live auf dem Handy) per Mehrfachauswahl; pro Runde wird eine Art gelost – gleich für beide Teams. Nach jedem Begriff Auflösung + Pause, dann startet der Timer | 1 pro erratenem Begriff für jedes Teammitglied |
| 👉 Wer würde eher…? | Alle stimmen ab, wer am ehesten … würde | – (nur Spaß) |
| 📏 Schätzfrage | Zahl schätzen, Auflösung wenn alle geantwortet haben | 3 für die beste Schätzung |
| 🙋 Ich hab noch nie… | 8 Sätze nacheinander (je nach Spicyness). Wer es schon gemacht hat, hebt die Hand und erzählt – keine Eingabe am Handy | – (nur Spaß) |
| 🃏 Cards against Humanity | 5 Runden, jede Person hat 5 Karten auf dem Handy, legt die lustigste Antwort in die Lücke; alle stimmen anonym ab; nach jeder Runde eine neue Karte | +1 pro Rundensieg |

Bei jedem Spiel zeigt die App eine **geschätzte Dauer**, berechnet aus der Zahl der angemeldeten bzw. ausgewählten Personen (z. B. Cards against Humanity ≈ 1 + 5 × (2 + 0,25 × Personen) Minuten).

Gastgeber können Runden beenden oder löschen, Gäste entfernen und Punkte zurücksetzen.

## 📺 Moderator-Gerät
Ein Tablet (oder Laptop/Fernseher) wird beim Login als **„Moderator-Gerät“** angemeldet. Es spielt nicht mit, sondern:
- zeigt das aktuelle Spiel groß an (Bühne) und startet Spiele,
- spielt bei allem Neuen einen **Signalton** und **liest Fragen, Antworten und Ergebnisse vor** (nur dieses Gerät liest vor),
- steuert Scharade, „Ich hab noch nie“ und Cards against Humanity.

Nach dem Anmelden einmal auf **„Moderation starten“** tippen – Browser erlauben Ton und Sprache erst nach einem Fingertipp. Am besten in Safari (iPad) oder Chrome (Android) öffnen, Lautstärke hoch, Stummschalter aus. Falls die Sprachausgabe blockiert ist, zeigt die App einen Hinweis.

## ⚙️ Einstellungen für den Abend
Gastgeber und Moderator legen hier fest: die **Spicyness** des Abends (😇 Entspannt · 😏 Frech · 🌶️ Spicy) – sie bestimmt, welche Zufallsfragen, „Wer würde eher“-Fragen, „Ich hab noch nie“-Sätze, Scharade-Begriffe und Karten vorkommen –, die erlaubten Darstellungsarten, Zeit pro Begriff und Pause bei der Scharade sowie ob und wie oft **automatisch Zufallsfragen** kommen. Zufallsfragen kommen nie, während ein Spiel läuft.

## 🧪 Demo-Modus
Mit `?demo` am Ende der Adresse (z. B. `https://majagillian.github.io/GamesWithFriends/?demo`) spielen drei simulierte Gäste mit. Nichts wird gespeichert.

---

## Einrichtung (einmalig, ca. 5 Minuten)

Die App selbst liegt auf GitHub Pages: **https://majagillian.github.io/GamesWithFriends/**
Damit alle Handys denselben Spielstand sehen, braucht sie eine kleine Echtzeit-Datenbank. Der kostenlose Tarif von **Firebase** reicht dafür völlig.

### 1. Firebase-Datenbank anlegen
1. Öffne <https://console.firebase.google.com>, melde dich mit einem Google-Konto an und lege ein Projekt an (z. B. „dinner-with-friends“, Google Analytics aus).
2. Wähle links **Build → Realtime Database → Datenbank erstellen**, Standort **Belgien (europe-west1)**, „**Im Testmodus starten**“.
3. Trag im Tab **Regeln** Folgendes ein und tippe auf **Veröffentlichen**:
   ```json
   { "rules": { ".read": true, ".write": true } }
   ```
   ⚠️ So kann jeder mit dem Link mitspielen. Das ist für einen Abend in Ordnung. Stell die Regeln danach wieder auf `false`.
4. Kopiere im Tab **Daten** die Adresse oben, z. B. `https://dinner-with-friends-xxxx-default-rtdb.europe-west1.firebasedatabase.app`.

### 2. In der App verbinden
1. Öffne die App, melde dich als **Gastgeber** an und tippe auf **„🔌 Datenbank verbinden“**.
2. Füge die Adresse ein und tippe auf **Verbinden**. Oben steht dann **🟢 live**.
3. Unter **Gäste → 📱 Gäste einladen** (oder am Moderator-Tablet „QR-Code für Gäste zeigen“) findest du Link und QR-Code. **Die Datenbank-Adresse steckt im Link**, Gäste müssen also nichts einstellen.

> Ohne Verbindung zeigt die App „🔴 nicht verbunden“, und jedes Gerät spielt nur für sich.
> Alternativ kannst du die Adresse fest im Code eintragen (`FIREBASE_CONFIG` oben in `index.html`). Dann funktioniert auch der einfache Link ohne `?db=…`.

### GitHub Pages (bereits eingerichtet)
Unter **Settings → Pages** ist **Deploy from a branch → `main` / `(root)`** eingestellt. Jede Änderung auf `main` ist nach etwa einer Minute online.

## Benachrichtigungen – was funktioniert
- **App ist offen:** Bei jeder neuen Runde erscheint ein Banner mit Ton und Vibration. Wenn du selbst dran bist (z. B. beim Darstellen in der Scharade), ist der Hinweis zusätzlich hervorgehoben.
- **App im Hintergrund:** Wenn die Benachrichtigungen erlaubt wurden, kommt eine System-Benachrichtigung, solange der Browser die Seite noch aktiv hält. Auf Android/Chrome klappt das gut.
- **iPhone:** Auf dem iPhone funktionieren System-Benachrichtigungen nur, wenn die Seite über *Teilen → Zum Home-Bildschirm* installiert wurde (ab iOS 16.4).
- **App komplett geschlossen:** In diesem Fall kommen keine Benachrichtigungen an. Dafür bräuchte es einen eigenen Push-Server. Am Tisch reicht es aber, die App einfach offen zu lassen.

## Testen ohne Datenbank
Ohne Konfiguration läuft die App im **Demo-Modus**. Öffne `index.html` dann in zwei Tabs desselben Browsers (mit `python3 -m http.server`). Die Tabs synchronisieren sich miteinander.

## Anpassen
Alle Fragen, Quiz-Fragen, Scharade-Begriffe, Schätzfragen, „Ich hab noch nie“-Sätze (`NEVER`, `NEVER18`) und Karten (`CAH_BLACK`, `CAH_WHITE`) stehen als Listen oben in `index.html` und lassen sich dort leicht erweitern. Wenn du `ROOM` änderst, startet ein komplett frischer Abend.
