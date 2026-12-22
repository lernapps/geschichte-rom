---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

Explainer „Rom: von der Stadt zum Weltreich“ (`geschichte-rom`), Strang `geschichte/antike`, Deutsch und Englisch,
Epic Geschichte (lernapps/apps#546, Issue #506). Gemeinsame Regeln des Epics: `docs/konzepte/epic/regeln.md` im Branch
`konzepte/geschichte` von lernapps/app-templates; sie gelten vor dem Issue-Text.

## Curriculum

Lehrpläne Hessen (HE LP 6.5), Bayern (BY G6 LB5) und Nordrhein-Westfalen (NW IF2) für das Fach Geschichte; Orientierung,
nicht Pflicht. Die Lernlandkarte (`https://lernapps.net/apps/map/geschichte.json`, Strang `antike`) sagt, welche
Bausteine geübt werden. In Titeln und Texten steht keine Klassenstufe, weil die Themen je Bundesland in anderen Jahren
unterrichtet werden.

## Competencies

Kapitel 1 `gruendung-republik`: Wiederholung `vorwissen` (`recap`: quelle-und-darstellung, monarchie, attische-demokratie);
`gruendungssage` (gruendungssage-roms); `herrschaftsformen`; `republik` (roemische-republik); `patrizier-plebejer`
(patrizier-und-plebejer); `familie` (roemische-familie).

Kapitel 2 `weltreich-kaiserzeit`: `expansion` (expansion-roms); `krise` (krise-der-republik); `caesar-augustus`
(caesar-und-augustus); `leben-in-rom` (leben-in-rom).

Kapitel 3 `provinzen-erbe`: Wiederholung `vorwissen` (`recap`: spuren-der-vergangenheit, attische-demokratie);
`romanisierung`; `limes`; `christen` (christen-im-roemischen-reich); `erbe` (erbe-der-antike).

Aufgaben-Ids stehen in den Seiten (`src/<kapitel>/<seite>.yaml`, Abschnitt `uebung`).

## Content structure

- Eine Seite: Abschnitte `einstieg` (Szene der Familie, Quelle oder Bild), `erklaerung` (Text, Karte, Schaubild, Tabelle),
  `uebung`. Das erste Seite jedes Kapitels beginnt mit `leitfrage` und dem Zeitstrahl (G-01), die letzte endet mit
  `urteil` („Meine Antwort auf die Leitfrage“: `multiple-choice` Belege, `single-choice` Urteilsart).
- Je Seite 3 bis 5 Aufgaben aus `single-choice`, `multiple-choice`, `true-false`, `number`, `ordering`, `matching`.
- Länge: Ziel höchstens etwa 400 Wörter Lesetext je Seite. Verständlichkeit geht vor Kürze; lange Seiten klar in Absätze teilen.
- Offene Aufgabe (`open-task`) am Kapitelende, wo Parteien gegeneinander handeln: „Beschreibe in eigenen Worten, wie die
  Lage … war und was die Menschen dazu brachte, …“ mit Musterantwort; die Inhaltspunkte verweisen auf den Abschnitt, der sie lehrt.
- Die Familie (alles erfunden, sagt jede Szene): Senator Gaius Marcius, seine Frau Fabia, Tochter Marcia, Sohn Lucius,
  der Sklave Philon (Kapitel 1 und 2, um 63 bis 14 v. Chr.); Marcus Marcius, ein Nachfahre und Offizier am Limes um 100
  (Kapitel 3). Echte Personen sprechen nur mit Worten aus Quellen, mit „echt“ gekennzeichnet.

## Terminology

Du-Form, einfache Sprache. Fachwörter erklärt auf jeder Seite beim ersten Vorkommen und als `definition` (Glossar):
Republik, Senat, Konsul, Volkstribun, Patrizier, Plebejer, pater familias, Provinz, Prinzipat, Limes, Romanisierung u. a.
Jahreszahlen „753 v. Chr.“, „um 100“; Jahrhunderte „16. Jahrhundert“. Englisch: plain English, „you“, „753 BC“.
„Kaiser“ erst ab Augustus; Augustus nannte sich „princeps“ (erster Bürger).

## Language (Nachtrag 6)

- Gutes Deutsch nach Wolf Schneider: kurze Sätze, starke Verben, konkrete Wörter. Englisch ebenso.
- Ein Gedanke je Absatz. Der Text sagt, wie Aussagen zusammenhängen (weil, deshalb, trotzdem), und zeigt die Motive jeder Partei.
- Vor Tabelle, Karte und Schaubild steht ein Satz, welche Frage sie beantworten.
- „Darstellung“ steht nur neben einer Quelle. Dieselbe Sache heißt auf allen Seiten gleich.
- Jede `ZeitstrahlAnzeige` setzt `texte.ausschnitt` („Ausschnitt“ / „Close-up“).

## Exercise patterns

- `ordering`: **keine Zahl in den Optionen** (keine Jahre, Mengen, Nummern, auch nicht als Wort wie „zwölf“); Zahlen stehen
  in Rückmeldung und Lösung.
- Quelle: `quote` mit `origin`, `source`, `licence`, danach `table` (Quellenkärtchen: Was? Wer? Wann? Für wen? Warum?
  Überrest oder Tradition?). Eine Übung bringt ihr Material mit (Text, Zitat, Bild), Komponenten gehen nicht als Material.
- Karte (G-02): `vue-component KarteAnzeige` mit Ständen; Karten-Übungen mit einem `figure` (Kartenbild als SVG) oder
  `labelled-figure` als Material.
- Schaubild (G-03): `vue-component SchaubildAnzeige`; Übung mit Quelle als `quote`.
- Rückmeldung (`info`, `explanation`) sagt warum, verrät die Lösung nicht.

## Components

Bei der ersten Nutzung erklärt eine kurze Szene, was man sieht und was man bedienen kann; spätere Seiten nennen nur die
Aufgabe. Eine Seite zeigt keine Marke, keinen Ort und keinen Legendeneintrag, den sie nicht braucht oder erklärt (Gebiete,
die die Fläche der Karte füllen, bleiben). Eine Übung zielt nur auf Fehler, die die Seite vorher erklärt hat.

| Name | Einführung | Bedienung | Begriffe | Beschriftungen |
|---|---|---|---|---|
| Zeitstrahl (`ZeitstrahlAnzeige`) | `gruendung-republik/gruendungssage` | nur ansehen | „große Zeiten“, dunkler Balken, Ausschnitt, „Eingetragen“ | „Maßstab: große Zeitleiste“, „Ausschnitt“ / „Close-up“, „Eingetragen:“, „Schon vor Rom:“ (`frueher` nur, wenn der Text Ägypten und Griechenland braucht) |
| Karte (`KarteAnzeige`) | `weltreich-kaiserzeit/expansion` | Knöpfe über der Karte wechseln den Zeitpunkt (bei einem Stand keine) | Gebiet (Farbe mit Muster), Punkt = Ort, dicker Rand = neu, Buchstaben auf schmalen Bildschirmen | Knöpfe „Um 500 v. Chr.“, „264 v. Chr.“, „14 n. Chr.“, „117 n. Chr.“; „Stand der Karte“, „Gebiete:“, „Orte:“, „Neu:“; jedes Gebiet hat auf allen Karten dasselbe Muster (`rom-gebiete.yaml`), Nachbarn verschiedene |
| Schaubild (`SchaubildAnzeige`) | `gruendung-republik/republik` | nur ansehen; schmal Kästen untereinander ohne Pfeile | Kasten, Pfeile als Sätze, durchgestrichen = gab es nicht mehr | „Schaubild: …“, „Die Pfeile als Sätze:“, „Volk“, „Amt“, „Versammlung“, „Herrscher“, „bis“; `wegSatz` ohne Punkt vor der Klammer (Datum endet auf „Chr.“) |
| Bild mit Marken (`labelled-figure`) | `weltreich-kaiserzeit/expansion` (Übung), `leben-in-rom` | Zuordnen über die Marken | Marke | Marken sind Zahlen 1, 2, 3; gleiche Dinge heißen in Legende und Übung gleich |
| Quellenkärtchen (`table`) | `gruendung-republik/gruendungssage` | nur lesen | Quelle, Überrest, Tradition | Zeilen „Was?“, „Wer?“, „Wann?“, „Für wen?“, „Warum?“, „Überrest (zufällig) oder Tradition (absichtlich)?“; englische Antworten beginnen mit „Remains:“, „Tradition:“ oder „Both:“ |

Kurven gibt es in dieser App nicht.

## Figures

Eigene SVG in `src/images/` (nur Schaubilder, Karten, Rekonstruktionen), in den Daten als „Zeichnung“ oder „Nachzeichnung“ benannt, Lizenz CC0-1.0, Quelle „eigene
Zeichnung“. Kein Text im SVG (Beschriftung über `labelled-figure` oder Props). Die Kartenbilder `karte-*.svg` sind
aus denselben Daten wie die Karte erzeugt (Küsten: Natural Earth über world-atlas, gemeinfrei/ISC). Jede Karte, jedes
Schaubild hat seinen Inhalt auch als Text (`nojs`, Sätze unter dem Bild).

Bilder: Originalfotos mit Nachweis (Wikimedia Commons, `figure` mit `author`, `licence`): `woelfin.jpg`, `muenze-augustus.jpg`, `res-gestae.jpg`, `vindolanda-291.jpg`, `porta-nigra.jpg`, `limes-wachturm.jpg`. Berühmte Bilder und Fundstücke nie nachzeichnen (Regel des Epics). Eigene Zeichnung nur für `insula.svg` (Rekonstruktion), `karte-146.svg`, `karte-limes.svg` (Kartenbilder aus den
Kartendaten). Kartendaten in `src/data/`: `mittelmeer-grundkarte.yaml` (kopiert aus app-templates, Komponentenvorlage G-02),
`rom-gebiete.yaml`, `rom-orte.yaml` (erzeugt aus Längen und Breiten; Gebiete werden auf das Land beschnitten, spätere
Gebiete liegen in der Datei weiter hinten und überdecken frühere). Komponenten in `src/components/` sind Kopien der
Vorlagen aus app-templates (Branch `konzepte/geschichte`, `docs/konzepte/komponenten/`).

## Sources

Antike Texte nur in eigener Übersetzung oder Nacherzählung, so gekennzeichnet: Livius, Ab urbe condita 1 und 2;
Polybios 1 und 6; Plutarch, Tiberius Gracchus; Res Gestae Divi Augusti 34; Tacitus, Agricola 21 und Annalen 15;
Plinius, Briefe 10,96; Juvenal, Satire 10; Vindolanda-Tafel 291. Karte und Daten: Lernlandkarte `map/geschichte.yaml`.
Im Zweifel weglassen; was ungeprüft ist, steht im Pull Request.

## Adding a chapter or round

1. Baustein in der Lernlandkarte prüfen (`strand: geschichte/antike`), Seite als `src/<kapitel>/<seite>.yaml` mit
   `competencies`.
2. Seite in `pages` der `chapter.yaml`, Kapitel in `chapters` der `src/app.yaml`.
3. Muster wie oben: Einstieg, Erklärung, Übung; Deutsch und Englisch vollständig; neue Karten-Stände in
   `src/data/rom-gebiete.yaml`, `rom-orte.yaml`.
4. `npx vp check --fix`, `npx --no -- lernapps check`, Commit.

## Rules learned from mistakes

- Texte mit Doppelpunkt oder Komma in YAML immer in Anführungszeichen setzen, sonst bricht der Build.
- Quellenangaben (`source`) von Bildern und Zitaten sind Sprach-Maps (`{ de: …, en: … }`).
- `ordering`: keine Ziffer und keine Zahl in den Optionen, auch nicht ausgeschrieben.
