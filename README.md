# Digitaler Produktkatalog mit Bestellsystem für den Großhandel

> 🇬🇧 [English version below](#english)
>
> Der Quellcode liegt in einem privaten Repository. Diese Seite beschreibt das Projekt.

Eine Web-Anwendung für einen Lebensmittelgroßhändler, der Restaurants, Hotels und Cafés beliefert.
Sie ersetzt lange PDF-Produktlisten und Bestellungen per Zuruf: Der Kunde scannt den **QR-Code auf der
Visitenkarte** seines Vertreters, sieht den Katalog im Browser, stellt seine Liste zusammen und schickt
sie **per WhatsApp** ab. Keine App, keine Registrierung. Gleichzeitig landet jede Bestellung geordnet
im System des Händlers.

**Status:** Pilotversion fertig und online, Rückmeldung des Kunden steht aus.

---

## Das Problem und die Lösung

| Vorher | Mit dem Katalog |
|---|---|
| PDF mit vielen Seiten, kaum Fotos | Durchsuchbarer Katalog mit Fotos, auf dem Handy bedienbar |
| Bestellungen als freier Text im Chat | Einheitliche Nachricht mit Artikelnummer, Marke, Menge und Einheit |
| Bestellungen von Hand übertragen | Jede Bestellung ist automatisch gespeichert und abrufbar |
| Unklar, welcher Vertreter zuständig ist | Der QR-Code ordnet den Kunden seinem Vertreter zu |

## Funktionen

**Kunden**
- QR-Code scannen → Katalog → Liste → Bestellung per WhatsApp, ohne Konto
- Suche, die Tippfehler verzeiht und türkische Sonderzeichen versteht; Filter nach Kategorie und Marke
- Vier Ansichten: Liste, zwei oder drei Spalten, Liste ohne Fotos (spart Datenvolumen)
- Fotogalerie zum Wischen, die Bestellliste bleibt auf dem Handy gespeichert

**Vertreter**
- Eigene Katalogadresse mit druckfertigem QR-Code für die Visitenkarte
- Übersicht der eigenen Bestellungen
- Vertretung bei Urlaub oder Krankheit: Bestellungen an Kollegen umleiten, ohne neue Visitenkarten

**Verwaltung**
- Produkte mit Fotos, Marken, Kategorien, Verpackungsangaben, Einheiten und Lagerstatus pflegen
- Fotos werden beim Hochladen automatisch verkleinert und in drei Größen gespeichert
- Alle Bestellungen an einem Ort, Benutzerverwaltung mit Rollen

## Technik

| Bereich | Eingesetzt |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| Backend | Supabase: PostgreSQL, Auth, Storage |
| Serverlogik | PL/pgSQL-Funktionen (Bestellung, Zuordnung zum Vertreter, Umleitung) |
| Tests | Vitest, Testing Library (über 480 automatisierte Tests), SQL-Tests für Migrationen |
| Hosting | Vercel und Supabase, beide in Frankfurt |

## Sicherheit und Datenschutz

- **Row Level Security** auf allen Tabellen: Vertreter sehen nur ihre eigenen Bestellungen
- **Bestellungen laufen nur über den Server**: Der Browser kann keine Bestellung direkt in die Datenbank schreiben
- **Schutz vor Missbrauch und Doppelbestellungen**: Begrenzung der Versuche, eindeutige Kennung je Bestellung
- **Bestellungen bleiben nachvollziehbar**: Name, Artikelnummer und Einheit werden im Stand der Bestellung gespeichert
- **Datensparsamkeit:** kein Kundenkonto, nur die für die Bestellung nötigen Angaben

## Arbeitsweise

- **Vom echten Problem ausgehend:** erst den Arbeitsalltag im Betrieb verstehen, dann entwerfen
- **Testgetriebene Entwicklung (TDD):** erst der fehlschlagende Test, dann der Code
- Größere Funktionen beginnen mit einem schriftlichen Konzept und einer Vorschau zum Vergleichen
- Datenbankänderungen als versionierte Migrationen, jeweils mit eigenem SQL-Test
- Entwicklung mit KI-Unterstützung (Claude Code, OpenAI Codex): Konzept, Entscheidungen,
  Prüfung und Tests liegen bei mir

## Über mich

Ich bin **Ferdi Korkut** und entwickle Web-Anwendungen, die im Betriebsalltag wirklich Arbeit abnehmen:
von der ersten Idee über Gestaltung und Datenbank bis zur fertigen Anwendung im Netz.

Ein weiteres Projekt: [QResto – digitales Bestell- und Speisekartensystem für die Gastronomie](https://github.com/ferdikorkut/qresto-demo)

Sie haben ein ähnliches Vorhaben oder möchten mehr sehen? Schreiben Sie mir über mein
[GitHub-Profil](https://github.com/ferdikorkut).

---

<a id="english"></a>

# Digital product catalogue and ordering system for wholesale

> The source code lives in a private repository. This page describes the project.

A web application for a food wholesaler that supplies restaurants, hotels and cafés. It replaces long
PDF product lists and informal orders: the customer scans the **QR code on their sales rep's business
card**, browses the catalogue, builds a list and sends it **via WhatsApp**. No app, no sign-up. At the
same time, every order is stored neatly in the wholesaler's system.

**Status:** pilot version finished and online, awaiting customer feedback.

## The problem and the solution

| Before | With the catalogue |
|---|---|
| PDF with many pages and hardly any photos | Searchable catalogue with photos, made for phones |
| Orders as free text in a chat | Consistent message with item code, brand, quantity and unit |
| Orders copied over by hand | Every order is stored automatically and easy to find |
| Unclear which rep is responsible | The QR code links the customer to their rep |

## Features

**Customers**
- Scan QR code → catalogue → list → order via WhatsApp, no account
- Search that forgives typos and understands Turkish characters; filters by category and brand
- Four views: list, two or three columns, list without photos (saves mobile data)
- Swipeable photo gallery, the order list stays saved on the phone

**Sales reps**
- Personal catalogue address with a print-ready QR code for the business card
- Overview of their own orders
- Cover for holidays or sick leave: redirect orders to a colleague without printing new cards

**Management**
- Maintain products with photos, brands, categories, packaging, units and stock status
- Photos are resized automatically on upload and stored in three sizes
- All orders in one place, user management with roles

## Tech stack

| Area | Used |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| Backend | Supabase: PostgreSQL, Auth, Storage |
| Server logic | PL/pgSQL functions (ordering, rep assignment, redirection) |
| Testing | Vitest, Testing Library (more than 480 automated tests), SQL tests for migrations |
| Hosting | Vercel and Supabase, both in Frankfurt |

## Security and privacy

- **Row Level Security** on every table: reps only see their own orders
- **Orders only go through the server**: the browser cannot write an order to the database directly
- **Protection against abuse and duplicate orders**: limited attempts, unique identifier per order
- **Orders stay traceable**: name, item code and unit are stored as they were at the time of ordering
- **Data minimisation:** no customer account, only the details needed for the order

## How I work

- **Starting from the real problem:** understand the daily work first, then design
- **Test-driven development (TDD):** failing test first, then the code
- Larger features start with a written design and a preview to compare options
- Database changes as versioned migrations, each with its own SQL test
- Developed with AI assistance (Claude Code, OpenAI Codex): concept, decisions, review and tests
  are my responsibility

## About me

I am **Ferdi Korkut**, and I build web applications that take real work off people's hands: from the
first idea through design and database to the finished application online.

Another project: [QResto – digital ordering and menu system for the hospitality industry](https://github.com/ferdikorkut/qresto-demo)

Have a similar project in mind or want to see more? Reach me through my
[GitHub profile](https://github.com/ferdikorkut).
