# BankSystem

Ein professionelles deutsches Bank- und Wirtschaftssystem für Minecraft mit CoinsEngine-Integration, Krediten, Inflation, Steuern, Festgeld, Bonität und Discord-Wirtschaftslogs.

---

# Features

## Vollständiges Bankensystem

* Bankkonten
* Überweisungen
* IBAN/Kontonummern
* Sparkonten
* Festgeld
* Transaktionsverlauf
* Kontosperren

---

## Kredit-System

* Dynamische Kredite
* Kreditangebote
* Kreditraten
* Mahnsystem
* Strafzinsen
* Kontoeinschränkungen
* Bonitätsabhängige Genehmigungen

---

## Wirtschaftssystem

* Inflation
* Wirtschaftslagen
* Dynamische Zinssätze
* Steuer-System
* Marktpreis-Modifikatoren

---

## Bonitäts-System

* Kreditwürdigkeit von 0–100
* Dynamische Änderungen
* Positive & negative Faktoren
* Einfluss auf Kredite & Zinsen

---

## CoinsEngine Integration

* Vollständige CoinsEngine API Nutzung
* Keine eigene Economy
* Vault optional als Fallback
* Echtgeldbewegungen über CoinsEngine

---

## Discord Webhook System

* Automatische Wirtschafts-Embeds
* Inflationsmeldungen
* Wirtschaftslagen
* Live-Wirtschaftslogs

---

# Voraussetzungen

```txt
Paper 1.20.4+
Java 17 oder Java 21
CoinsEngine
```

Optional:

```txt
Vault
```

---

# Unterstützte Datenbanken

```txt
SQLite
MySQL
MariaDB
```

---

# Hauptsysteme

```txt
Bankkonto-System
IBAN-System
Kredit-System
Bonitäts-System
Steuer-System
Inflations-System
Festgeld-System
Sparsystem
Mahnsystem
Wirtschaftslage-System
Discord-Webhook-System
```

---

# Bankkonto-System

Jeder Spieler erhält automatisch:

```txt
IBAN/Kontonummer
Bonität
Kontoverlauf
Kreditstatus
Steuerstatus
Sperrstatus
```

Beispiel-IBAN:

```txt
MC-DE-8392-1847-6621
```

---

# Commands

## Bank

```txt
/bank
/bank hilfe
/bank kontostand
/bank einzahlen <betrag>
/bank abheben <betrag>
/bank überweisen <spieler> <betrag>
/bank überweiseniban <iban> <betrag>
/bank iban
/bank verlauf
/bank sperrstatus
```

---

## Kredit

```txt
/kredit
/kredit info
/kredit angebot <betrag> <tage>
/kredit aufnehmen <betrag> <tage>
/kredit bezahlen <betrag>
/kredit rate
/kredit status
/kredit liste
```

---

## Sparen

```txt
/sparen
/sparen einzahlen <betrag>
/sparen abheben <betrag>
/sparen zinsen
/sparen festgeld <betrag> <tage>
/sparen festgeldliste
/sparen kündigen <id>
```

---

## Steuer

```txt
/steuer
/steuer status
/steuer bezahlen
/steuer verlauf
/steuer erklärung
```

---

## Admin

```txt
/bankadmin reload
/bankadmin info <spieler>
/bankadmin setbonität <spieler> <wert>
/bankadmin sperren <spieler> <grund>
/bankadmin entsperren <spieler>
/bankadmin setinflation <prozent>
/bankadmin steuer <spieler> <betrag> <grund>
/bankadmin kreditreset <spieler>
/bankadmin kontoreset <spieler>
/bankadmin logs <spieler>
/bankadmin wirtschaft <boom/stabil/rezession/krise/hyperinflation>
```

---

# Wirtschaftssystem

## Wirtschaftslagen

```txt
Boom
Stabil
Rezession
Krise
Hyperinflation
```

Diese beeinflussen:

```txt
Kreditzinsen
Sparzinsen
Steuern
Marktpreise
Kreditgenehmigungen
Festgeldzinsen
```

---

# Inflation

Admin Command:

```txt
/bankadmin setinflation <prozent>
```

Beispiel:

```txt
§6§lBANK §8» §cDie Inflation liegt nun bei 8.4%.
```

---

# Kredit-System

## Kreditarten

```txt
Mini-Kredit
Standard-Kredit
Großkredit
Risiko-Kredit
Firmen-Kredit
Notfall-Kredit
```

## Kreditberechnung

Abhängig von:

```txt
Bonität
Inflation
Wirtschaftslage
Spielzeit
offenen Steuern
aktiven Krediten
Risiko-Level
```

---

# Bonitäts-System

## Stufen

```txt
90-100 = Sehr gut
75-89 = Gut
55-74 = Mittel
35-54 = Schwach
0-34 = Kritisch
```

---

# Festgeld-System

Beispiele:

```txt
7 Tage = 2%
14 Tage = 5%
30 Tage = 12%
60 Tage = 22%
```

Vorzeitige Kündigungen erzeugen Strafgebühren.

---

# Steuer-System

## Steuerarten

```txt
Einkommenssteuer
Verkaufssteuer
Vermögenssteuer
Grundstückssteuer
Firmensteuer
Luxussteuer
Strafsteuer
```

---

# Discord Webhook System

Automatische Discord-Embeds bei:

```txt
Inflationsänderungen
Wirtschaftsänderungen
Wirtschaftsereignissen
```

## Beispiel-Embed

```txt
Wirtschaftsmeldung

Aktuelle Inflation: 8.4%
Wirtschaftslage: Krise
Kreditzinsen: +3.2%
Sparzinsen: -1.5%
Steuern: +2.0%
Marktpreise: +6.0%
```

---

# Permissions

```txt
bank.use
bank.kontostand
bank.einzahlen
bank.abheben
bank.ueberweisen
bank.ueberweiseniban
bank.verlauf
bank.iban

bank.kredit.use
bank.kredit.angebot
bank.kredit.aufnehmen
bank.kredit.bezahlen

bank.sparen.use
bank.sparen.festgeld

bank.steuer.use

bank.admin
bank.admin.logs
bank.admin.sperren
bank.admin.inflation
bank.admin.wirtschaft
```

---

# Config-Dateien

```txt
config.yml
messages.yml
gui.yml
database.yml
coinsengine.yml
loans.yml
taxes.yml
interest.yml
inflation.yml
discord.yml
permissions.yml
```

---

# Technische Features

```txt
Async Datenbankzugriffe
Caching-System
Auto-Save
Reload-System
Admin-Logs
Anti-Dupe-Schutz
professionelles Fehlerhandling
```

---

# CoinsEngine

Das Plugin nutzt vollständig die CoinsEngine API.

## Wichtig

```txt
Keine eigene Economy
CoinsEngine Pflicht
Vault optional
```

