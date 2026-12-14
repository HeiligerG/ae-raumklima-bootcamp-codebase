# app/ – deine App

!!! danger "KI ist verboten"
    Während des Bootcamps darfst du **keine KI-Tools** verwenden – nicht für Fragen, nicht für Code, nicht für Erklärungen.

    **Deine Quellen:** [QUELLEN.md](QUELLEN.md) (W3Schools, MDN) und dein Trainer (1:1).

!!! info "Wichtigste Regel"
    Du arbeitest **alleine** in deinem eigenen Fork. Es gibt keine
    Teams, keine Pair-Programming-Sessions. Du baust **deine** App,
    nicht eine gemeinsame.

## Was gehört in `app/`?

| Datei | Wofür | Wann |
|---|---|---|
| `index.html` | Struktur und Inhalt | Tag 1 anlegen |
| `style.css` | Aussehen und Layout | Tag 1 anlegen |
| `script.js` | Werte/Verlauf, später Daten laden | Tag 1 anlegen |
| `data.json` | Datei-Fallback (Stufe 2, Objekt mit `items`) | Tag 2 anlegen |
| `QUELLEN.md` | W3Schools-Links + KI-Verbot | Tag 1 lesen |
| `snapshot-strategie.md` | Kurzfassung des aktuellen Datei-Fallbacks | Ab Tag 2/3 nachschlagen |

`app/` ist dein **Hauptprojekt**. HTML, CSS, JS und JSON sind
noch keine fertigen Produktdateien, sondern werden im Lernweg
selbst angelegt. Zusätzlich legst du für die Übungen die Ordner
`uebungen/tag-1/` bis `tag-3/` im Fork an. Sie sind eigenständig;
ihre flache `data.json` liegt jeweils neben der Übungs-HTML.

## Setup (einmalig)

Falls noch nicht gemacht:

1. **VS Code öffnen** in diesem `app/`-Ordner:
   ```bash
   code app/
   ```
2. **Live Server Extension** installieren (in VS Code)
3. **`index.html` selbst anlegen** (Projekt Tag 1), falls noch nicht vorhanden
4. **Rechtsklick auf `index.html`** → **Open with Live Server**
5. Der Browser öffnet sich automatisch

## Datenquelle

Deine App lädt ihre Daten vom **SuvaSense-Backend**, das vom
Trainerteam zentral bereitgestellt wird. Die URL bekommst du am
Tag 3 vom Trainer.

```javascript
// In script.js, ganz oben:
const API_BASE = 'http://<vom-trainer-bekanntgegeben>:8080/api/v1';
// Demo-Seriennummer im Tag-3-Beispiel: DEMO-001, mit Trainer abgleichen.
```

### Zwei-Stufen-Fallback

1. **API** (SuvaSense-Backend, wenn verfügbar)
2. **`data.json`** (lokale Demo-Datei bei API-Fehlern, auch beim Erststart)

Beide Antworten sind Objekte mit `items`; `getBundles` gibt
direkt `data.items` zurück. Kein `localStorage` im Pflichtpfad,
keine Garantie für vollständigen Offlinebetrieb: Live Server
und Datei müssen erreichbar bleiben.

Aktuelle Details: [Datei-Fallback im Lernleitfaden](https://heiligerg.github.io/ae-raumklima-bootcamp/projekt/fallback-strategie/).
Die lokale [Fallback-Notiz](snapshot-strategie.md) fasst diesen Datenweg zusammen.

## Workflow

Einmal einen Arbeitsbranch anlegen (`git switch -c my-dashboard`),
falls noch keiner besteht. Denselben Branch über die Woche nutzen;
kein Branch pro Tag und keine PR-Pflicht.

1. **Theorie lesen** im [Lernleitfaden](https://heiligerg.github.io/ae-raumklima-bootcamp/)
2. **Übung durcharbeiten** (Schritt für Schritt, Beispiel-Code abtippen)
3. **Projekt weiterbauen** in `app/` (alleine, mit DevTools)
4. **Commit + Push** auf deinen Fork:
   ```bash
   git add .
   git commit -m "Tag X: Was ich gebaut habe"
   git push -u origin my-dashboard  # erster Push, später git push
   ```
5. **Im Lernleitfaden Self-Check** machen am Tagesende

Diese Abfolge gilt für Tag 1–3; Tag 4 bleibt frei, Tag 5 ist Demo/Abschluss.

## Was du NICHT tust

- ❌ **Andere Repos klonen** – du brauchst nur diesen Fork
- ❌ **Übung und Hauptprojekt vermischen** – Übungen in `uebungen/`, Projekt in `app/`
- ❌ **KI-Tools verwenden** – siehe [QUELLEN.md](QUELLEN.md)
- ❌ **Tägliche neue Branches** – ein einfacher Arbeitsbranch reicht
- ❌ **Pull Requests** – du brauchst keinen Reviewer
- ❌ **Code von Mitlernenden kopieren** – Einzelarbeit!

## Hilfe

In dieser Reihenfolge:

1. **W3Schools** – [QUELLEN.md](QUELLEN.md) hat die Links
2. **MDN** – für Details
3. **DevTools (F12)** – Konsole zeigt oft die Antwort
4. **Trainer fragen** – 1:1, kurze präzise Frage

## Wichtige Links

- [QUELLEN.md](QUELLEN.md) – W3Schools + KI-Verbot
- [Datei-Fallback](https://heiligerg.github.io/ae-raumklima-bootcamp/projekt/fallback-strategie/) – aktueller Datenweg
- [Lernleitfaden online](https://heiligerg.github.io/ae-raumklima-bootcamp/) – Theorie, Übungen, Projekte

!!! tip "Tag 1: Klein anfangen"
    Deine erste Datei braucht nur 5 Zeilen. Nicht überfordern.
    **Lies das Theorie-Modul zuerst**, dann die Übung, dann das Projekt.
    Das Projekt wächst über 4 Tage – nicht alles auf einmal.
