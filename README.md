# Claude-Skill: „USt-ID zu Billbee" einrichten

Mit diesem Skill richtet Claude die Shopify-App [BB-Experte: USt-ID zu Billbee](https://apps.shopify.com/bb-experte-ust-id-zu-billbee)
in deinem Shop ein und prüft die nötigen Einstellungen in Shopify und Billbee.

Die App überträgt die USt-ID deiner EU-Firmenkunden aus dem Shopify-Checkout an Billbee. Billbee schreibt die Rechnung dann
als innergemeinschaftliche Lieferung: netto und mit USt-ID.

## Was Claude macht – und was nicht
- Claude liest zuerst alle Einstellungen und zeigt dir, was passt und was fehlt.
- Claude ändert nur wenige, fest benannte Schalter, und nur nach deinem Ja.
- Du selbst meldest dich an, bestätigst das Abo der App und tippst das Billbee-API-Passwort ein. Claude sieht keine Passwörter.
- Claude entscheidet nichts Steuerliches. Ob du EU-Umsatzsteuer oder OSS nutzt, klärst du mit deiner Steuerberatung.

## Voraussetzungen
- Claude mit Browser-Steuerung, zum Beispiel Claude Code oder die Claude-Desktop-App mit der Erweiterung „Claude in Chrome".
  Ohne Browser-Steuerung führt dich Claude Schritt für Schritt durch dieselben Punkte.
- Du bist im selben Browser bei Shopify (Admin) und Billbee angemeldet.

## Installation
Kopiere den Ordner `ust-id-zu-billbee-einrichten` in deinen Skills-Ordner:

```bash
git clone https://github.com/felix1doll-art/ust-id-zu-billbee-skill.git
```

```bash
mkdir -p ~/.claude/skills && cp -R ust-id-zu-billbee-skill/ust-id-zu-billbee-einrichten ~/.claude/skills/
```

Starte Claude neu und schreibe zum Beispiel: „Richte die USt-ID-App in meinem Shop ein."

## Hilfe
- Anleitung mit Bildern: https://bb-experte.de/shopify-ustid-billbee-installieren
- Fragen: f.doll@bb-experte.de

Dieser Skill stammt von BB-Experte. Er ist kein Produkt von Billbee oder Shopify. Billbee ist eine Marke der Billbee GmbH,
Shopify eine Marke der Shopify Inc. Nutzung auf eigene Verantwortung, keine Steuerberatung.
