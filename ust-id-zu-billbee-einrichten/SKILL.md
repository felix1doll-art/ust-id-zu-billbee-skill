---
name: ust-id-zu-billbee-einrichten
description: Richtet die Shopify-App „BB-Experte: USt-ID zu Billbee" im eigenen Shop ein und prüft alle nötigen Einstellungen in Shopify und Billbee (EU-Umsatzsteuer, USt-ID-Feld im Checkout, Billbee-Shop, Ländereinstellungen, Hinweistext, Checkliste in der App). Nutzen bei „USt-ID-App einrichten", „USt-ID zu Billbee einrichten", „prüfe meine USt-ID-App", „warum ist meine EU-Firmenkundenrechnung in Billbee brutto".
---

# „USt-ID zu Billbee" im eigenen Shop einrichten

Du hilfst einer Händlerin oder einem Händler, die Shopify-App **„BB-Experte: USt-ID zu Billbee"** einzurichten.
Die App überträgt die von Shopify geprüfte USt-ID von EU-Firmenkunden an Billbee, damit Billbee die Rechnung als
innergemeinschaftliche Lieferung (netto, mit USt-ID) schreibt. Dieser Skill stammt vom App-Anbieter BB-Experte, nicht von
Billbee oder Shopify. Anleitung mit Bildern: https://bb-experte.de/shopify-ustid-billbee-installieren

Sprich die Person in ihrer Sprache an (Standard: Deutsch, Du). Halte dich kurz und sag nach jedem Abschnitt, was der Stand ist.

## Was du brauchst
- Einen Browser, den du steuern kannst (z. B. Claude in Chrome), in dem die Person bei **Shopify (Admin)** und **Billbee**
  angemeldet ist. Ohne Browserzugriff: Führe die Person Schritt für Schritt durch dieselben Punkte und lass dir die Werte nennen.
- Rechte der Person: in Shopify Apps installieren, Einstellungen für Checkout und Steuern; in Billbee Einstellungen für Shops
  und Steuern.

## Regeln, die immer gelten
1. **Erst lesen, dann fragen, dann ändern.** Stelle zuerst den Ist-Zustand aller Punkte fest und zeige ihn als Liste
   (passt / muss geändert werden / kann ich nicht sehen). Ändere nur, was in der Tabelle „Soll-Zustand" steht, und nur nach
   einem Ja der Person. Speichere jede Änderung einzeln und lies sie danach zurück.
2. **Diese Schritte macht die Person selbst:** anmelden, Einmal-Codes, das Abo der App bestätigen (30 Tage kostenlos, danach
   der im App Store angezeigte Monatspreis) und das Billbee-API-Passwort eintippen. Tippe nie Passwörter, zeige keine an und
   öffne die API-Zugangsdaten in Billbee nicht.
3. **Steuerliche Entscheidungen triffst du nicht.** Ob und in welchen Ländern der Shop Umsatzsteuer erhebt (OSS, Registrierungen)
   und wie Billbee bei innergemeinschaftlichen Lieferungen rechnet, prüfst du nur. Passt etwas nicht, erkläre es und verweise
   auf die Steuerberatung. Du gibst keine Steuerberatung.
4. **Nichts anderes anfassen:** keine Bestellungen, Rechnungen, Kunden, Regeln, Layouts oder andere Apps ändern oder löschen.
   Fällt dir dort etwas auf, sag es nur.
5. Prüfe zu Beginn, dass es der richtige Shop und das richtige Billbee-Konto ist (Shopname oben in beiden Oberflächen nennen
   und bestätigen lassen). Bei mehreren Shops fragen, welcher gemeint ist. Prüfe das Billbee-Konto vor jeder Änderung dort noch
   einmal: Wer mehrere Billbee-Konten nutzt, ist im Browser immer nur in einem angemeldet.
6. Oberflächen ändern sich. Findest du einen Punkt nicht dort, wo er hier steht, suche ihn über die Einstellungen-Suche oder
   lass ihn dir zeigen. Rate nicht und klicke nichts auf Verdacht.

## Ablauf

### 1. Shopify prüfen
- **Einstellungen → Steuern und Zollgebühren → Europäische Union:** Wird im eigenen Land MwSt. erhoben und für die übrige EU
  (OSS oder Registrierung je Land)? Nur dann zeigt Shopify das USt-ID-Feld und lässt bei gültiger Nummer die MwSt. weg.
  Fehlt das: nicht einschalten, sondern Regel 3.
- **Einstellungen → Checkout → Kundeninformationen → „USt-IdNr. des Unternehmens":** Soll „Optional" (oder „Erforderlich").
  Steht dort „Nicht einschließen": nach Ja auf „Optional" stellen und speichern.
- Merke dir die eigene USt-ID des Shops (Steuern → EU → eigenes Land → Bearbeiten zeigt sie; Dialog ohne Speichern schließen).

### 2. App installieren
- Ist die App unter **Einstellungen → Apps** schon installiert, weiter mit Schritt 3.
- Sonst: https://apps.shopify.com/bb-experte-ust-id-zu-billbee öffnen → „Installieren". Zeige der Person vorher, worauf die
  App zugreift (Kunden, Bestellungen), und klicke „Installieren" erst nach ihrem Ja.
- Die App zeigt danach die Abo-Karte. **Die Person klickt selbst** auf „Kostenlos testen" und „Genehmigen".

### 3. Billbee prüfen und einstellen
| Wo in Billbee | Einstellung | Soll |
|---|---|---|
| Einstellungen → Shops → der Shopify-Shop → Allgemein | Mindestalter der Bestellung in Minuten | 5 oder mehr |
| ebenda | Gutschrift bei Storno erzeugen | an |
| ebenda | WebHooks deaktivieren | **aus** (Haken leer) |
| Einstellungen → Steuereinstellungen → Ländereinstellungen | IGL setzen, wenn USt. Id / VAT Id vorhanden | an |
| Einstellungen → Auftragsdokumente → USt. Hinweise | Text für innergemeinschaftliche Lieferung | nicht leer, z. B. „Steuerfreie innergemeinschaftliche Lieferung (§ 4 Nr. 1b i. V. m. § 6a UStG)." |

Hinweise:
- **Achtung, Ländereinstellungen:** Die Seite zeigt nach dem Öffnen oft falsche Platzhalter (z. B. „IGL setzen" aus und
  „Bei IGL: Ist Netto = Brutto"), auch noch nach einer Minute und nach dem Neuladen. Klicke deshalb zuerst einmal auf die
  Reiter-Überschrift „Ländereinstellungen" oben (das ändert nichts) – danach springen die Schalter auf die echten Werte.
  Lies die Werte erst dann, und lies sie ein zweites Mal nach ein paar Sekunden; nur wenn beide Male dasselbe steht, gilt es.
  Speichere dort nie, solange du nicht sicher bist, dass die Anzeige stimmt – sonst überschreibst du echte Einstellungen mit
  den Platzhaltern. Bist du unsicher, lass die Person die Werte selbst ablesen und ändern.
- **USt. Hinweise:** Graue Schrift in den Feldern ist nur ein Platzhalter, kein gespeicherter Text. Das Feld für die
  innergemeinschaftliche Lieferung ist das dritte; Sprache „DE" (bei weiteren Rechnungssprachen fragen).
- Einen vorhandenen Hinweistext nicht überschreiben. Den Beispieltext nur vorschlagen; die Person entscheidet über den Wortlaut.
- In den Ländereinstellungen steht auch „Bei IGL: …" (wie Billbee den Nettobetrag bildet). **Nicht umstellen.** Steht dort
  „Ist Netto = Brutto" und der Shop verkauft mit Nettopreisen, weise darauf hin, dass Rechnungen dann zu hoch ausfallen können,
  und empfiehl, das mit dem App-Support oder der Steuerberatung zu klären.

### 4. In der App fertig einrichten
App im Shopify-Admin öffnen (Apps → „BB-Experte: USt-ID zu Billbee"). Die App lädt ein paar Sekunden und läuft in einem
eingebetteten Fenster – arbeite mit Screenshots, wenn du den Inhalt nicht als Text lesen kannst. Nach jedem Klick verschiebt
sich die Seite leicht: vor dem nächsten Klick neu hinsehen.
1. **Billbee verbinden:** Die Person aktiviert in Billbee unter Einstellungen → Billbee API den Zugang, vergibt ein
   API-Passwort und trägt Benutzername (E-Mail des Billbee-Hauptkontos) und API-Passwort **selbst** in der App ein →
   „Verbinden und prüfen". Danach „Shop wählen": den Eintrag mit „passt zu diesem Shop".
2. **Checkliste:** Hake nur Punkte ab, die du in Schritt 1 und 3 wirklich bestätigt hast. War die App früher schon einmal
   installiert, können alte Haken gesetzt sein – prüfe sie genauso und entferne, was nicht stimmt.
3. **Land des Unternehmens** passend zum Firmensitz. **Eigene USt-ID** eintragen und speichern; die Meldung muss
   „Eigene USt-ID gespeichert." lauten.

### 5. Abschlussprüfung
- Oben in der App: Status „Läuft", Shopify „verbunden, neue Bestellungen werden gemeldet", Billbee „verbunden als …, Shop …",
  Einrichtung „8 von 8 erledigt".
- Protokoll unten: Neue Bestellungen erscheinen dort. Bei Inlandsbestellungen ist „Keine USt-ID angegeben" richtig.
- Sag ehrlich, was noch nicht belegt ist: Erst eine Bestellung eines Firmenkunden aus einem anderen EU-Land mit gültiger
  USt-ID zeigt, dass die Rechnung in Billbee netto mit USt-ID entsteht. Biete an, das bei der nächsten solchen Bestellung
  gemeinsam anzusehen. Lege keine Testbestellung an, wenn die Person es nicht ausdrücklich möchte.

### 6. Abschlussbericht
Kurz und in dieser Reihenfolge: was du geändert hast (mit vorherigem Wert), was schon passte, was die Person noch tun muss,
was dir sonst aufgefallen ist.

## Wenn etwas nicht klappt
- **USt-ID-Feld fehlt in den Checkout-Einstellungen:** EU-Umsatzsteuer wird in Shopify nicht erhoben (Schritt 1).
- **„Shop wählen" zeigt den Shop nicht:** In Billbee muss der Shopify-Shop verbunden sein und Bestellungen haben. Sonst Support.
- **Status „Störung":** Meldung in der Zeile lesen. Meist ist das API-Passwort falsch oder die Billbee-API nicht aktiviert.
  Nach einer Neuinstallation kann ein alter Störungsstatus stehen bleiben, bis Billbee wieder verbunden ist.
- **Rechnung trotz USt-ID brutto:** Mindestalter unter 5 Minuten, „IGL setzen" aus, oder eine Billbee-Regel erzeugt die
  Rechnung sofort beim Import. Siehe https://bb-experte.de/billbee-rechnung-zeitverzoegert
- **Rechte fehlen:** Sag genau, welches Recht fehlt, und brich diesen Punkt ab, statt Umwege zu suchen.
- Support des App-Anbieters: f.doll@bb-experte.de
