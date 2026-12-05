# GarageFlow

Planning- en online-boekingssysteem voor onafhankelijke autogarages in Nederland. React + TypeScript + Supabase, deploybaar op Vercel. De hele interface is Nederlands.

> **Status: eerste versie (v0.1).** Zie "Wat werkt" en "Wat nog niet". Niets hier is getest met echte klanten.

## Wat werkt (en hoe het getest is)

| Onderdeel | Inhoud | Getest |
|---|---|---|
| Accounts | Registreren, inloggen, uitloggen, garage aanmaken, eigenaar/medewerker | Alleen met nagebootste backend |
| Dashboard | Afspraken vandaag, komende 7 dagen, auto's in de garage, wachten op akkoord, klaar voor ophalen | Render-test + echte queries via PostgREST |
| Agenda | Dag-, week- en maandweergave, kolom per monteur, kleuren per status, klik op leeg vak = nieuwe boeking, klik op afspraak = bewerken, slepen om te verplaatsen (computer), tijd blokkeren | Render-tests; indeling en zomertijd in unit tests; slepen **niet** in een echte browser getest |
| Boekingen | Lijst met zoeken en filter, statuswissel, annuleren, interne notities, statusgeschiedenis | Via PostgREST |
| Monteurs | Toevoegen, bewerken, (de)activeren, werktijden, pauzes, max. afspraken per dag | Via PostgREST |
| Diensten | Eigen diensten, voorbeelddiensten, duur, buffer, prijs, monteurs per dienst, online boeken aan/uit | Render-test + PostgREST |
| Beschikbaarheid | Openingstijden, werktijden, pauzes, vakantie of gesloten dagdelen, geblokkeerde tijd | Database-tests |
| Publieke boekpagina | `/garage/<naam>`: dienst, dag, tijd, gegevens, bevestiging met referentie en uitleg dat het de inleverafspraak is | Render-test + PostgREST + race-test |
| Dubbele boekingen | De database staat geen overlappende afspraken per monteur toe; gelijktijdige boekingen getest | 12 parallelle pogingen: precies 1 resp. 2 gelukt |
| Isolatie tussen garages | Row Level Security + samengestelde sleutels | 29 + 25 database-checks, 29 API-checks |
| Demo-garage | Knop "Demo-garage aanmaken": aparte garage met 3 monteurs, diensten, uren en 15 boekingen in alle 9 statussen, duidelijk gelabeld | Database-tests |
| Boekingslink + insluitcode | In Instellingen; bruikbaar als afspraaklink in Google Bedrijfsprofiel (geen Reserve with Google) | Niet apart getest |

Tests: `npm test` (52 unit- en render-tests), `scripts/test-db.sh` (103 database-checks + race-test), `scripts/test-api.sh` (29 API-checks via PostgREST).

## Wat nog niet (eerlijk)

- **Nooit gedraaid tegen een echt Supabase-project.** Database en API-laag zijn getest op gewone Postgres 16 + PostgREST met een nagebootst `auth`-schema. Supabase Auth (registratie, e-mailbevestiging), Storage (logo-upload) en de browser zelf zijn **niet** getest. Verwacht dat de eerste echte deploy kleine problemen aan het licht brengt.
- Geen e-mail: geen bevestigingsmail en geen knop "Stuur bericht: auto is klaar". De bevestigingspagina zegt dit eerlijk. WhatsApp is niet aanwezig.
- Beschikbaarheid per dienst (bijvoorbeeld APK alleen op bepaalde dagen) ontbreekt.
- Slepen werkt met de muis; op touchscreens verplaats je via Bewerken.
- Klantgegevens zijn in een bestaande boeking niet bewerkbaar.
- Geen rate limiting of captcha op de publieke boekpagina: **doe dit vóór echt gebruik** (spam-risico).
- Abonnement: alleen een statusveld (€ 19,95 staat als tekst). Geen Stripe, geen betalingen.
- Tijdzone staat vast op Europe/Amsterdam; tijdsloten per 15 minuten; online boeken tot 120 dagen vooruit.
- Handmatig inplannen mag buiten werktijden en op geblokkeerde tijd (bewuste keuze); online boeken niet.
- Eén garage per gebruiker. TypeScript-types zijn met de hand geschreven (genereer ze later met `supabase gen types`). Teksten staan deels in `src/lib/nl.ts`, deels direct in de componenten.
- Afspraak: `bookings.ends_at` = start + duur + buffer (de buffer houdt de monteur bezet).

## Installeren en draaien

Vereist: Node.js 20+ en een Supabase-project.

1. **Database**: maak een Supabase-project. Open *SQL Editor*, plak de inhoud van `supabase/setup_all.sql` en voer die **één keer** uit. (Of gebruik de bestanden in `supabase/migrations/` met de Supabase CLI.)
2. **Auth-instellingen** (Supabase, Authentication): zet *Site URL* op je Vercel-adres en voeg `http://localhost:5173` en je Vercel-adres toe bij *Redirect URLs*. E-mailbevestiging mag aan of uit; het registratieformulier ondersteunt beide.
3. **Sleutels**: kopieer *Project URL* en de *anon public key* (Settings, API).
4. Lokaal: `cp .env.example .env.local`, vul beide waarden in, dan `npm install` en `npm run dev`.

## Op GitHub zetten

```bash
git remote add origin https://github.com/JOUW-NAAM/garageflow.git
git push -u origin main
```
Maak de repository bij voorkeur **privé**. Er staan geen geheimen in de code (de anon key is bedoeld om publiek te zijn; `.env*` staat in `.gitignore`). De GitHub Actions in `.github/workflows/ci.yml` draaien typecheck, tests, build en de database-tests bij elke push.

## Op Vercel zetten

1. Vercel, *Add New Project*, importeer de GitHub-repository. Framework wordt automatisch *Vite*; build `npm run build`, output `dist` (staat ook in `vercel.json`, inclusief de rewrite zodat links als `/garage/naam` werken).
2. Zet onder *Environment Variables*: `VITE_SUPABASE_URL` en `VITE_SUPABASE_ANON_KEY`.
3. Deploy. Voeg het Vercel-adres toe aan de Redirect URLs in Supabase (stap 2 hierboven).
4. Ontbreken de variabelen, dan toont de app "Configuratie ontbreekt" in plaats van te crashen.

## Eerste rondgang na de deploy

1. Registreer je garage, of kies in het welkomstscherm de **Demo-garage**.
2. Instellingen: openingstijden. Monteurs: toevoegen en werktijden. Diensten: voorbeelddiensten of eigen diensten, monteurs koppelen.
3. Agenda: klik op een leeg vak, maak een boeking en sleep hem naar een ander vak.
4. Open de boekingslink uit Instellingen in een privévenster en boek als klant. Controleer dat de boeking in de agenda staat.
5. Maak een tweede account met een tweede garage en controleer dat je niets van de eerste ziet.

## Structuur

```
src/                 React-app (pages, components, features/calendar, lib)
supabase/migrations/ 001 schema, 002 isolatie/rollen/triggers, 003 beschikbaarheid + publieke boeking, 004 app-functies/demo/opslag
supabase/tests/      SQL-tests, race-test, API-smoke-test
scripts/             test-db.sh, test-api.sh
```

Publieke bezoekers raken nooit tabellen aan: alleen `get_public_garage`, `get_available_slots`, `create_public_booking` en `is_slug_available`. Alle slotlogica staat in de database (migratie 003), niet in TypeScript.

## Volgende stappen (voorstel)

1. Echte Supabase-test en de problemen die daaruit komen.
2. Rate limiting en captcha op publiek boeken.
3. E-mail via een Supabase Edge Function (bevestiging, "auto is klaar") met de `notifications`-tabel als wachtrij.
4. Beschikbaarheid per dienst, klantgegevens bewerken, touch-slepen.
5. Stripe-abonnement (€ 19,95 per maand), privacyverklaring en verwerkersovereenkomst.
