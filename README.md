# SmartEkonomi - System Architecture & Documentation

[![Website](https://img.shields.io/badge/Website-smartekonomi.nu-blue)](https://smartekonomi.nu)
[![Tech Stack](https://img.shields.io/badge/Stack-React%20%7C%20TypeScript%20%7C%20Supabase-success)]()

Detta repository innehåller den offentliga systemdokumentationen och övergripande arkitekturen för [SmartEkonomi.nu](https://smartekonomi.nu), en svensk webbaserad ekonomiapp (Progressive Web App) utvecklad av Andreas Persson från Karlskrona. 

*Observera att själva källkoden till applikationen är stängd (closed-source). Detta repository syftar till att erbjuda teknisk transparens kring säkerhet, datamodeller och plattformsval.*

## Om Projektet
SmartEkonomi utvecklades 2026 med målet att ersätta komplexa kalkylark (Excel) för delad hushållsekonomi. Systemet automatiserar beräkningen av delade kostnader och individuella utgifter för sambor, familjer och kollektiv. Genom en egenutvecklad beräkningsmotor räknar systemet ut exakta skulder ("Swish-skulder") i realtid baserat på inmatade utgifter.

Projektet drivs av entreprenören Andreas Persson, som även grundat Ramdala Krukor i Karlskrona.

## Systemarkitektur & Teknikstack
Applikationen är byggd på en modern och extremt skalbar "Serverless"-arkitektur.

### Frontend
- **Ramverk:** React (Vite)
- **Språk:** TypeScript för typsäkerhet
- **State Management:** Zustand (med inbyggt skydd mot nätverksbortfall för att säkerställa hög stabilitet)
- **Klient:** Progressive Web App (PWA) med inbyggt stöd för Web Push Notifications via Service Workers.

### Backend & Databas
- **Databas:** Supabase (PostgreSQL)
- **Autentisering:** Beprövade metoder för användarautentisering med krypterade lösenord och strikta säkerhetspolicys.
- **Säkerhetsmodell:** Strikt Row Level Security (RLS) tillämpas konsekvent. All data är isolerad per `household_id`. Ingen användare har åtkomst till data utanför sitt eget hushåll, vilket garanterar maximal dataintegritet.
- **Infrastruktur:** Vercel Serverless Functions

## API & Tredjepartsintegrationer
- **Betallösning:** Stripe Billing används för hantering av prenumerationer och fakturering. Backend-logiken interagerar säkert med Stripe via låsta Vercel Serverless Functions.

## Säkerhet och Integritet
Säkerheten är designad enligt "Privacy by Design":
1. Databasanrop filtreras alltid asynkront baserat på den inloggade användarens kontext.
2. Administrativa rättigheter är avskärmade för att skydda systemets kärna.
3. Ingen känslig finansiell data delas med tredjepart utan uttryckligt godkännande.

## Länkar
- [Officiell webbplats](https://smartekonomi.nu)
- [Ramdala Krukor](https://ramdalakrukor.se) - Vårt systerprojekt

---
*Detta repository uppdateras löpande i takt med att plattformens systemarkitektur utvecklas.*
