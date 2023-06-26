<!--
# dd.mm.2023 - x-te Vorlesungswoche

## Anwesenheit

_Die folgenden Personen waren an diesem Tag anwesend:_

- [X] David Ruitter (@davidrui6)
- [X] Christoph Nienhaus (@shadow578)
- [X] Eric Bennemann (@be85832)
- [X] Rafael Koenig (@rkoenig1904)
- [X] Tobias Thiemann (@Tabisch)

## Was wurde heute gemacht?

## Zeitlicher Rahmen
08:15 Uhr - 12:00 Uhr

## Plan für die kommende Woche
-->



# 20.06.2023 - 12. Vorlesungswoche

## Anwesenheit

_Die folgenden Personen waren an diesem Tag anwesend:_

- [X] David Ruitter (@davidrui6)
- [X] Christoph Nienhaus (@shadow578)
- [X] Eric Bennemann (@be85832)
- [X] Rafael Koenig (@rkoenig1904)
- [X] Tobias Thiemann (@Tabisch)

## Was wurde heute gemacht?

@be85832
- Reservierung und Probefahrt Buchungsfunktions erstellt / Änderungen der Zwischenzeitlichen Änderungen reviewed
- Datenbankschema angepasst für die Reservierung und Probefahrt (SalesAgentId ist optional)
- Anpassungen am Reservierung und Proberfahrt Branch umgesetzt
  - SalesAgentId entfernt
  - Toast hinzugefügt
  - Unbenutze Imports entfernt
  - Buttons in die CarPreviewCard eingebunden:
![grafik](https://github.com/DeltaCars/wiki/assets/73835171/d7cfdc61-2295-4106-b956-fd6e5cde4291)
- Kleine Verbesserungen nach der Besprechung des aktuellen Stands
  - Entfernen von Reservieren und Probefahrt Button für Mitarbeiter
  - Navbar ausgewähltes Element Highlight farbe
  - Finanzierungstab entfernen
  - Benutzerverwaltung => Überschrift anpassen
  - Überschrift bei der Lead Details mehr Margin
  - Sales Flow Dump entfernen
  - Direktzahlung Preis ist nicht passend, muss durch 100 geteilt werden


@shadow578:
- Implementierung Landingpage

@Tabisch
- Erstellung Dockerbuild

@rkoeing1904
- Projektkostenplanung Final
- Projekt Präsentation

@david-whs
- DMS Dokumentenupload in Anwendung integriert

## Zeitlicher Rahmen
08:15 Uhr - 12:00 Uhr

## Plan für die kommende Woche


# 13.06.2023 - 11. Vorlesungswoche

## Anwesenheit

_Die folgenden Personen waren an diesem Tag anwesend:_

- [X] David Ruitter (@davidrui6)
- [X] Christoph Nienhaus (@shadow578)
- [X] Eric Bennemann (@be85832)
- [X] Rafael Koenig (@rkoenig1904)
- [X] Tobias Thiemann (@Tabisch)

## Was wurde heute gemacht?

@shadow578 und @be85832:

- Implementierung Favoriten (API + UI)
- PRs mergen
- Image für Bilder erstellen

@Tabisch

- PRs lesen und freigeben
- DMS aufsetzen
- Docker Image für Bilder erstellen

@rkoenig1904
- Projektkostenplanung überarbeitet
- Soll/Ist Tabelle

@david-whs
- Cypress Tests hinzugefügt
- Setup Skript für Entwicklung erstellt
- Forms mit Formik Library umgesetzt

## Zeitlicher Rahmen
08:15 Uhr - 12:00 Uhr


# 06.06.2023 - 10. Vorlesungswoche

## Anwesenheit

_Die folgenden Personen waren an diesem Tag anwesend:_

- [X] David Ruitter (@davidrui6)
- [X] Christoph Nienhaus (@shadow578)
- [X] Eric Bennemann (@be85832)
- [X] Rafael Koenig (@rkoenig1904)
- [X] Tobias Thiemann (@Tabisch)

## Was wurde heute gemacht?

@Tabisch und @be85832:
Lead Übersicht umgesetzt:
![image](https://github.com/DeltaCars/wiki/assets/26881335/38e40450-7c25-4c93-b0d3-171a8c89b08d)

@shadow578
Implementierung Verkaufsassistent ("Sales Flow") https://github.com/DeltaCars/page/pull/69

@david-whs
Fahrzeugdetailseite implementiert

## Zeitlicher Rahmen
08:15 Uhr - 12:00 Uhr

## Plan für die kommende Woche





# 30.05.2023 - 9. Vorlesungswoche

## Anwesenheit

_Die folgenden Personen waren an diesem Tag anwesend:_

- [X] David Ruitter (@davidrui6)
- [X] Christoph Nienhaus (@shadow578)
- [X] Eric Bennemann (@be85832)
- [X] Rafael Koenig (@rkoenig1904)
- [X] Tobias Thiemann (@Tabisch)

## Was wurde heute gemacht?

@shadow578 und @be85832:

Implementierung API für verfügbare Filteroptionen (https://github.com/DeltaCars/page/pull/41).

Neue FilterBox Komponente erstellt und die vorhandene Dropdown Komponente integriert.
Allerdings noch nicht vollständig fertiggestellt:
![grafik](https://github.com/DeltaCars/wiki/assets/73835171/21ff3a99-402e-4b1c-aea8-bf09d12aa934)

@Tabisch

Datenanreicherung und -bereinigung
Weiterentwickelung Mockups Lead List und Lead Page

@david-whs
Fahrzeugvorschaukomponente fertig gestellt

## Zeitlicher Rahmen
08:15 Uhr - 12:00 Uhr

## Plan für die kommende Woche




# 23.05.2023 - Achte Vorlesungswoche

## Anwesenheit

_Die folgenden Personen waren an diesem Tag anwesend:_

- [X] David Ruitter (@davidrui6)
- [X] Christoph Nienhaus (@shadow578)
- [X] Eric Bennemann (@be85832)
- [X] Rafael Koenig (@rkoenig1904)
- [X] Tobias Thiemann (@Tabisch)

## Was wurde heute gemacht?
@be85832
- Überarbeitung der Sequenzdiagramme (Beschreibungen angepasst und ergänzt)
- Erstellen einer Dropdown Komponente zur Auswahl der Filter:
![grafik](https://github.com/DeltaCars/wiki/assets/73835171/7de094d5-0239-4398-a9fa-62cf9a10f501)
![grafik](https://github.com/DeltaCars/wiki/assets/73835171/85205485-1947-46ec-b3e4-9845f9d58677)
- Ergänzung des Wikis um einen Figma Zugriffslink




@Tabisch
- Daten weiter aufbereitet


@shadow578

Generieren und Importieren von Daten für Kunden (Tabelle Customers), Vertriebsma. (Tabelle SalesAgent), und Leads (Tabelle Leads) mittels OpenAI-API.
Siehe https://github.com/DeltaCars/db-data-tools/pull/2

@rkoeing1904
- Projektkostenplanung überarbeitet
- Soll/Ist Tabelle erstellt
- Verkaufsbelegt für Endkunden in HTML erstellt


@david-whs
- Eine Komponente für die Fahrzeugvorschau aus dem Design in Figma entwickelt.
![image](https://github.com/DeltaCars/wiki/assets/116106321/cfcce4cd-a0a0-47f0-a48e-d3e57e662e22)



## Zeitlicher Rahmen
08:15 Uhr - 12:00 Uhr

## Plan für die kommende Woche


# 16.05.2023 - Siebte Vorlesungswoche

## Anwesenheit

_Die folgenden Personen waren an diesem Tag anwesend:_

- [X] David Ruitter (@davidrui6)
- [X] Christoph Nienhaus (@shadow578)
- [X] Eric Bennemann (@be85832)
- [X] Rafael Koenig (@rkoenig1904)
- [X] Tobias Thiemann (@Tabisch)

## Was wurde heute gemacht?
@be85832
- Überarbeitung des GANTT Diagramms
- Risikoanalyse durchgeführt und dokumentiert
- Mockup Car Administration
![Figma](https://github.com/DeltaCars/wiki/assets/73835171/416a9ae1-41d9-4079-9d9f-0a2c975f1675)


@Tabisch
- Erweiterung des Lead Mockups 
- Mockups für die Verkaufs-/ Serviceprozesse erstellt

@shadow578
- Implementierung der apis für den Zugriff auf die Car und Lead Tabellen
- Implementierung eines list endpoints für die Filterung von Fahrzeugen und Lead, sowie der Sortierung der Fahrzeuge [Pull request](https://github.com/DeltaCars/page/pull/3)

@rkoeing1904
- Projektkostenplanung erstellt
- Rechnung überarbeitet
[DeltaCarsRechnung](https://github.com/DeltaCars/wiki/files/11486432/DeltaCarsRechnung01.pdf)


@david-whs
- Storybook für isolierte Komponentenentwicklung zur App hinzugefügt (https://storybook.js.org/)
![image](https://github.com/DeltaCars/wiki/assets/116106321/110f156c-86ee-45e3-afa1-bb4f0c3bb52c)
- Komponenten mit Hilfe des Storybooks begonnen entwicklen
![image](https://github.com/DeltaCars/wiki/assets/73835171/155ab3cc-7da2-4e5c-836a-5dc09677536d)



## Zeitlicher Rahmen
08:15 Uhr - 12:00 Uhr

## Plan für die kommende Woche



# 09.05.2023 - Sechste Vorlesungswoche

## Anwesenheit

_Die folgenden Personen waren an diesem Tag anwesend:_

<!-- war eine Personen nicht anwesend, das X aus der Box löschen -->
- [X] David Ruitter (@davidrui6)
- [X] Christoph Nienhaus (@shadow578)
- [ ] Eric Bennemann (@be85832)
- [X] Rafael Koenig (@rkoenig1904)
- [X] Tobias Thiemann (@Tabisch)

## Was wurde heute gemacht?
alle
- Backlogpflege

@david-whs
- Detailseite weiter designed

@Tabisch
- Mit dem Design für die Leadseite begonnen

@shadow578
- Klassendiagramm angepasst und inkonsistenzen aufgelöst
- Datenbankschema angepasst
- Datenimporter repariert

@rkoenig1904
- Template für Rechnungen in Word erstellt
- Zeiterfassung aufgesetzt

## Zeitlicher Rahmen
08:15 Uhr - 12:00 Uhr

## Plan für die kommende Woche
- Übergang von Designs auf echte Komponenten und Seiten



# 02.05.2023 - Fünfte Vorlesungswoche

## Anwesenheit

_Die folgenden Personen waren an diesem Tag anwesend:_

<!-- war eine Personen nicht anwesend, das X aus der Box löschen -->
- [X] David Ruitter (@davidrui6)
- [X] Christoph Nienhaus (@shadow578)
- [X] Eric Bennemann (@be85832)
- [X] Rafael Koenig (@rkoenig1904)
- [X] Tobias Thiemann (@Tabisch)

## Was wurde heute gemacht?
- Repository für die Anwendung angelegt
- T3 Stack aufgesetzt
- Datenbankschema in Prisma umgesetzt
- API für das Abrufen der Fahrzeuge erstellt
- Seite für das abrufen der Fahrzeugliste erstellt
- Beispieldaten von Sixt per UI-Path heruntergeladen
- Figma Komponenten überarbeitet

![image](https://user-images.githubusercontent.com/116106321/235632868-42190070-d3d0-4548-8b5f-e54043176c7f.png)


## Zeitlicher Rahmen
08:15 Uhr - 11:15 Uhr

## Plan für die kommende Woche
- Filter zum cars.getAll Endpunkt hinzufügen
- Figma Komponenten für Listen und Detailansicht fertigstellen
- Login und Register Seiten anpassen




# 25.04.2023 - Vierte Vorlesungswoche

## Anwesenheit

_Die folgenden Personen waren an diesem Tag anwesend:_

<!-- war eine Personen nicht anwesend, das X aus der Box löschen -->
- [ ] David Ruitter (@davidrui6)
- [X] Christoph Nienhaus (@shadow578)
- [X] Eric Bennemann (@be85832)
- [X] Rafael Koenig (@rkoenig1904)
- [X] Tobias Thiemann (@Tabisch)

## Was wurde heute gemacht?
- UML Sequenzdiagramm 3 und 4 in Draw.io umgesetzt
- Die Mockups [Fahrzeugliste](https://github.com/DeltaCars/project/issues/7) und [Detailansicht](https://github.com/DeltaCars/project/issues/8) in Figma umgesetzt
- Möglichkeiten der Konvertierung von Figma in Code evaluiert (Chakra UI Figpilot)
- Projektstand mit Prof. Kruse besprochen
- Bugfix in Anwendungsfalldiagrammen


## Zeitlicher Rahmen
08:15 Uhr - 10:30 Uhr

## Plan für die kommende Woche
- T3 Stack aufsetzen
- Mit der Implementierung beginnen




# 18.04.2023 - Dritte Vorlesungswoche

## Anwesenheit

_Die folgenden Personen waren an diesem Tag anwesend:_

<!-- war eine Personen nicht anwesend, das X aus der Box löschen -->
- [ ] David Ruitter (@davidrui6)
- [X] Christoph Nienhaus (@shadow578)
- [X] Eric Bennemann (@be85832)
- [X] Rafael Koenig (@rkoenig1904)
- [X] Tobias Thiemann (@Tabisch)

## Was wurde heute gemacht?
- UML Sequenzdiagramm 3 und 4 skizziert
- UML Sequenzdiagramm 2 in Draw.io umgesetzt
- Mockups für die [Fahrzeugliste](https://github.com/DeltaCars/project/issues/7) und die [Detailansicht](https://github.com/DeltaCars/project/issues/8) vorgezeichnet auf Basis der Sixt Seite
- Projektstand mit Prof. Kruse besprochen


## Zeitlicher Rahmen
10:30 Uhr - 12:00 Uhr

## Plan für die kommende Woche
- Die beiden skizzierten Sequenzdiagramme in Draw.io umsetzen
- Mockups in Figma grob umsetzen um sie in der kommenden Woche besprechen zu können




# 11.04.2023 - Zweite Vorlesungswoche

## Anwesenheit

_Die folgenden Personen waren an diesem Tag anwesend:_

<!-- war eine Personen nicht anwesend, das X aus der Box löschen -->
- [X] David Ruitter (@davidrui6)
- [X] Christoph Nienhaus (@shadow578)
- [X] Eric Bennemann (@be85832)
- [X] Rafael Koenig (@rkoenig1904)
- [ ] Tobias Thiemann (@Tabisch)

## Was wurde heute gemacht?
- Die benötigten Funktionen unserer Anwendung weiter abgesteckt (Auf Basis der Geschäftsfälle)
- Klassendiagramm erweitert (https://github.com/DeltaCars/project/issues/18)
- Vercel Pricing geprüft, für das Hosting (https://vercel.com/pricing)
- Supabase Pricing für das Datenbank Hosting evaluiert (https://supabase.com/pricing)
- Projektstand mit Prof. Kruse besprochen
- Anwendungsfalldiagramme erstellt (https://github.com/DeltaCars/project/issues/19)
- Sequenzdiagramme gemeinsam skizziert 

## Zeitlicher Rahmen
10:00 Uhr - 13:00 Uhr

## Plan für die kommende Woche
- Die beiden skizzierten Sequenzdiagramme in Draw.io umsetzen
- Ein weiteres Sequenzdiagramm erstellen und in Draw.io umsetzen
- Beginnen mit den Mockups (Ideen sammeln)



# 04.04.2023 - Erste Vorlesungswoche

## Anwesenheit

_Die folgenden Personen waren an diesem Tag anwesend:_

<!-- war eine Personen nicht anwesend, das X aus der Box löschen -->
- [X] David Ruitter (@davidrui6)
- [X] Christoph Nienhaus (@shadow578)
- [X] Eric Bennemann (@be85832)
- [ ] Rafael Koenig (@rkoenig1904)
- [ ] Tobias Thiemann (@Tabisch)

## Was wurde heute gemacht?
- Erstellen des Github Repositorys
- Auswahl des Mockup Tools (https://www.figma.com)
- Erstellen eines Logos mit Figma
- Erstellen eines Wikis im Github Repository
- Erstellen eines Projektlogbuchs im Wiki
- Erstellen eines Projektes im Github Repository für die Planung

## Zeitlicher Rahmen
9:30 Uhr - 13:00 Uhr

## Plan für die kommende Woche
- Architekturentwurf https://github.com/DeltaCars/project/issues/4
- Zusätzliche Diagramme zu BPMN-Diagrammen erstellen
    - Klassendiagramm https://github.com/DeltaCars/project/issues/18
    - Anwendungsfalldiagramme https://github.com/DeltaCars/project/issues/19
    - Sequenzdiagramme https://github.com/DeltaCars/project/issues/20
