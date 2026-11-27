# 🦃 Friendsgiving-Spiele-App

Eine Web-App für euren Friendsgiving-Abend. Gäste melden sich mit Namen an (Gast oder Gastgeber), starten Spiele und bekommen bei jeder neuen Runde eine Benachrichtigung. Die Punkte werden den ganzen Abend über gesammelt.

## Spiele

| Spiel | Ablauf | Punkte |
|---|---|---|
| ❓ Random-Frage | Eine zufällige (änderbare) Frage geht an eine, mehrere oder alle Personen | Gastgeber kann +1 für die beste Antwort vergeben |
| 🧠 Quiz-Duell | 5 Fragen aus 5 verschiedenen Kategorien, allein oder gegeneinander | 1 pro richtige Antwort |
| 🎭 Scharade | 2 zufällige Teams, 10 Begriffe, 60 s Timer, reihum darstellen | 1 pro erratenem Begriff für jedes Teammitglied |
| 👉 Wer würde eher…? | Alle stimmen ab, wer am ehesten … würde | – (nur Spaß) |
| 📏 Schätzfrage | Zahl schätzen, Auflösung wenn alle geantwortet haben | 3 für die beste Schätzung |
| 🙋 Ich hab noch nie… | Vorgegebener (änderbarer) Satz, optional mit Ü18-Sätzen; ehrlich antworten | – (nur Spaß) |
| 🃏 Cards against Humanity | 5 Runden, jede Person hat 5 Karten auf dem Handy, legt die lustigste Antwort in die Lücke; alle stimmen anonym ab; nach jeder Runde eine neue Karte | +1 pro Rundensieg |

Bei jedem Spiel zeigt die App eine **geschätzte Dauer**, berechnet aus der Zahl der angemeldeten bzw. ausgewählten Personen (z. B. Cards against Humanity ≈ 1 + 5 × (2 + 0,25 × Personen) Minuten).

Gastgeber können Runden beenden oder löschen, Gäste entfernen und Punkte zurücksetzen.

---

## Einrichtung (ca. 15 Minuten)

GitHub Pages zeigt nur statische Seiten an. Damit alle Handys denselben Spielstand sehen, braucht die App zusätzlich eine kleine Echtzeit-Datenbank. Dafür reicht der kostenlose Tarif von **Firebase**.

### 1. Firebase-Datenbank anlegen
1. Auf <https://console.firebase.google.com> mit einem Google-Konto anmelden und auf **Projekt hinzufügen** tippen (z. B. „friendsgiving“). Google Analytics kann aus bleiben.
2. Im Menü **Build → Realtime Database → Datenbank erstellen** wählen. Als Standort „Europe-west1“ nehmen und **im Testmodus starten**.
3. Unter **Regeln** Folgendes eintragen und veröffentlichen:
   ```json
   { "rules": { ".read": true, ".write": true } }
   ```
   ⚠️ Damit kann jeder mit dem Link mitspielen. Das ist für einen Abend in Ordnung, aber stell die Regeln danach wieder auf `false`.
4. Über **Projekteinstellungen (Zahnrad) → Allgemein → Meine Apps → Web-App `</>`** eine App registrieren. Das Hosting dort *nicht* anhaken.
5. Das angezeigte `firebaseConfig`-Objekt kopieren.

### 2. Konfiguration eintragen
`index.html` öffnen und oben im Skript die Konfiguration einsetzen:
```js
const FIREBASE_CONFIG = {
  apiKey: "...",
  authDomain: "...",
  databaseURL: "https://...firebasedatabase.app",   // wichtig!
  projectId: "...",
  appId: "..."
};
const HOST_PIN = "1621";   // optional: Nur wer die PIN kennt, kann Gastgeber werden
```

### 3. Auf GitHub veröffentlichen
1. Auf <https://github.com/new> ein neues **öffentliches** Repository anlegen, z. B. `friendsgiving`.
2. **Add file → Upload files** wählen und alle Dateien dieses Ordners hochladen (`index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`, `README.md`). Danach **Commit**.
3. **Settings → Pages → Branch: `main` / `(root)` → Save** einstellen.
4. Nach etwa einer Minute ist die App unter `https://DEIN-NAME.github.io/friendsgiving/` erreichbar.

### 4. Gäste einladen
Schick den Link in die Gruppe oder mach daraus einen QR-Code für den Tisch. Im Tab **Gäste** gibt es außerdem einen Teilen-Button.

---

## Benachrichtigungen – was funktioniert
- **App ist offen:** Bei jeder neuen Runde erscheint ein Banner mit Ton und Vibration. Wenn du selbst dran bist (z. B. beim Darstellen in der Scharade), ist der Hinweis zusätzlich hervorgehoben.
- **App im Hintergrund:** Wenn die Benachrichtigungen erlaubt wurden, kommt eine System-Benachrichtigung, solange der Browser die Seite noch aktiv hält. Auf Android/Chrome klappt das gut.
- **iPhone:** Auf dem iPhone funktionieren System-Benachrichtigungen nur, wenn die Seite über *Teilen → Zum Home-Bildschirm* installiert wurde (ab iOS 16.4).
- **App komplett geschlossen:** In diesem Fall kommen keine Benachrichtigungen an. Dafür bräuchte es einen eigenen Push-Server. Am Tisch reicht es aber, die App einfach offen zu lassen.

## Testen ohne Firebase
Ohne Konfiguration läuft die App im **Demo-Modus**. Öffne `index.html` dann in zwei Tabs desselben Browsers (mit `python3 -m http.server`). Die Tabs synchronisieren sich miteinander.

## Anpassen
Alle Fragen, Quiz-Fragen, Scharade-Begriffe, Schätzfragen, „Ich hab noch nie“-Sätze (`NEVER`, `NEVER18`) und Karten (`CAH_BLACK`, `CAH_WHITE`) stehen als Listen oben in `index.html` und lassen sich dort leicht erweitern. Wenn du `ROOM` änderst, startet ein komplett frischer Abend.
