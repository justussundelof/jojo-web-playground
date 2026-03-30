# Examensarbete – JOJO Studio Webbplattform
**Justus Sundelof & Joel [Efternamn]**
Webbutveckling, [Lärosäte], [Termin/År]

---

## 1. Inledning

### 1.1 Bakgrund

JOJO Studio är ett varumärke med fokus på italiensk vintagemode. I samband med lanseringen av en fysisk butik gavs vi uppdraget att ta fram en komplett webbplattform. Plattformen skulle dels fungera som en webbshop riktad mot slutkund, dels innehålla ett skräddarsytt innehållshanteringssystem (CMS) avsett för butiksägarna själva att sköta löpande uppdateringar utan teknisk bakgrund.

Projektet innefattade alltså två parallella system med delvis olika målgrupper och krav: en estetiskt genomarbetad shoppingupplevelse för kund, och ett intuitivt administrativt gränssnitt för redaktör/butiksägare.

### 1.2 Syfte och frågeställning

Syftet med projektet var att:

- Bygga en funktionell och visuellt tilltalande webbshop anpassad för JOJO Studios målgrupp.
- Utveckla ett skräddarsytt CMS som gör det möjligt för en icke-teknisk användare att självständigt hantera produkter och webbplatsinnehåll.
- Undersöka och motivera tekniska val som ramverk, databasstruktur och bildhantering i förhållande till projektets specifika krav.

### 1.3 Avgränsningar

Projektet avgränsades till webbplattformen i sig. Uthyrningsfunktionalitet (rental) identifierades tidigt som ett möjligt framtida krav men implementerades inte. Fullständig betalningsintegration via Stripe sattes upp arkitekturellt men kördes i demoläge under projektets gång.

---

## 2. Metod

Projektet genomfördes som ett iterativt webbutvecklingsprojekt i nära dialog med uppdragsgivaren. Vi använde oss av ett agilt arbetssätt där vi regelbundet stämde av krav och demonstrerade delfunktioner.

Tekniska beslut dokumenterades löpande i PRD:er (Product Requirements Documents) som specificerade problem, önskad lösning och förväntad påverkan. Databasschemat utvecklades stegvis via numrerade migrationer för att säkert hantera förändringar i produktionsdata.

---

## 3. Teknisk lösning

### 3.1 Val av teknikstack

Vi valde **Next.js** (version 16, App Router) som ramverk. Next.js erbjuder en kombination av server-side rendering, statisk generering och klientrendering inom samma kodbas – en flexibilitet som passade väl för ett projekt med blandade behov: produktsidor som gynnas av SSR för SEO, och admin-gränssnittet som är rent klientbaserat.

Projektet är skrivet i **TypeScript** för typssäkerhet och bättre utvecklarupplevelse. Som stilramverk används **Tailwind CSS v4**, med egna typsnitt (GT Sectra, GT America, CLT) för att matcha JOJO Studios visuella identitet.

För animationer används **Framer Motion**, framför allt i admin-dashboarden för mjuka övergångar vid modalöppning.

### 3.2 Databas och backend – Supabase

Som databas och backend-as-a-service valde vi **Supabase**, vilket ger oss en PostgreSQL-databas med inbyggd autentisering, Row Level Security (RLS) och realtidsstöd.

**Databasschema (förenklat):**

```
article (produkttabell)
  ├── id, title, description, price
  ├── in_stock, for_sale (boolean)
  ├── measurements (JSONB)
  ├── category_id → categories
  ├── tag_id → tags
  └── size_id → sizes

categories (hierarkisk)
  ├── Kvinna → Kläder, Väskor & Accessoarer, Skor
  └── Man   → Kläder, Väskor & Accessoarer, Skor

product_images
  ├── article_id (FK)
  ├── image_url (Cloudinary-URL)
  ├── display_order
  └── is_primary

profiles (användarroller)
  ├── id (FK → auth.users)
  ├── email
  └── role (user | admin)

content (CMS-sidor)
  └── slug, title, content, seo_title, seo_description
```

Kategorisystemet är hierarkiskt: kön fungerar som toppnivå, under vilken produktkategorier sorteras. Detta ger ett naturligt flöde i produktformuläret där kategorialternativ filtreras utifrån valt kön.

Produktmått lagras som **JSONB** istället för fasta kolumner. Det innebär att olika plaggtyper kan ha helt olika måttfält (t.ex. byxor har grenskjortelängd, jackor har ärmängd) utan att databasschemat behöver ändras varje gång en ny kategori tillkommer.

### 3.3 Bildhantering – Cloudinary

Produktbilder hanteras via **Cloudinary**. Vid uppladdning i admin-gränssnittet signeras förfrågan server-side via `/api/cloudinary/sign` och skickas sedan direkt från klientens webbläsare till Cloudinary – utan att passera vår Next.js-server. URL:erna till de uppladdade bilderna sparas i `product_images`-tabellen.

Cloudinary tillhandahåller automatisk bildoptimering direkt i URL:en (upplösning, format, kvalitet) vilket innebär att vi inte behöver en separat bildbehandlingspipeline i applikationen.

En identifierad brist med detta upplägg är att vi saknar automatisk borttagning av bilder från Cloudinary när en produkt raderas. Bildfilerna blir alltså kvar i Cloudinary-lagret som orphaned assets – detta var känt men deprioriterades under projektets tidsram.

### 3.4 Autentisering och behörighet

Supabase Auth används för email/lösenordsbaserad inloggning. Roller hanteras i en separat `profiles`-tabell (`user` | `admin`). Behörighetskontroll sker i Next.js **middleware** (`middleware.ts`) som skyddar:

- `/admin/*` – kräver admin-roll
- `/checkout` och `/profile` – kräver inloggad användare

Om en ej inloggad användare försöker nå en skyddad sida redirectas de till startsidan med en `redirectTo`-parameter för att kunna returneras efter inloggning.

### 3.5 Betalning – Stripe

Stripe sattes upp arkitekturellt med en API-route (`/api/checkout`) som skapar en checkout-session med korrekt radartiklar, valutakonvertering till SEK och tillåtna länder (SE, NO, DK, FI, US, CA, GB). Betalningsflödet testades inte fullt ut med riktiga transaktioner under projekttiden, och i demot används ett simulerat orderflöde med 1,5 sekunders fördröjning för att imitera ett lyckat köp.

---

## 4. Webbshopen

### 4.1 Produktgalleri och navigering

Startsidan presenterar produkterna i ett responsivt rutnät. Varje produktkort visar primärbild, titel och pris. Klick på ett kort öppnar en produktmodal via Next.js **Intercept Routes** (`@modal`-mönstret) – vilket innebär att URL:en uppdateras till produktsidan men bakgrunden behåller sin vy. Vid direktnavigering till produktens URL visas istället en fullsidig produktsida.

### 4.2 Produktmodal

Produktmodalen visar:
- Bildgalleri med primärbild och miniatyrnavigering (hämtat från `product_images`-tabellen)
- Titel, pris i SEK, beskrivning
- Kategori, storlek, tagg, lagerstatus
- Mått (om tillgängliga)
- Knapp för att lägga i varukorg

### 4.3 Varukorg och kassa

Varukorgen hanteras via **React Context** med `useReducer` och persisteras i **localStorage**. Kassan beräknar delsumma, frakt (49 kr, fri frakt över 500 kr) och moms (25% svensk moms).

### 4.4 Önskelista

Önskelista implementerades parallellt med varukorgen och följer samma mönster med localStorage-persistens och React Context.

---

## 5. Det skräddarsydda CMS:et

### 5.1 Övergripande design

Admin-gränssnittet nås via `/admin` och är skyddat av middleware. Dashboarden är uppdelad i två huvuddelar:

1. **Produkthantering** – lista, skapa, redigera och radera produkter
2. **Innehållshantering** – redigera statiska sidor (Om oss, Kontakt, Nyhetsbrev, Butiken, Avtryck, Integritetspolicy)

Designfilosofin för admin-gränssnittet var enkelhet: en icke-teknisk användare ska kunna logga in och utföra vanliga uppdateringar utan att behöva förstå databasstrukturen bakom.

### 5.2 Produktformulär

Produktformuläret (`ProductForm.tsx`, ~720 rader) täcker:

- Grundläggande information: titel, beskrivning, pris
- Könsberoende kategorival (kategorierna filtreras dynamiskt utifrån valt kön)
- Tagg, storlek
- Status: lagerförd, till salu
- Dynamiska måttfält beroende på kategori
- Uppladdning av flera bilder med Cloudinary

### 5.3 Innehållsredigering

Statiska sidor redigeras via `EditContentForm.tsx` med slug-baserad hämtning från `content`-tabellen. Formuläret stöder titel, brödtext (med HTML) samt SEO-fält. Varje sida sparas och hämtas via slug (t.ex. `about`, `contact`).

---

## 6. Vad som inte gick som förväntat

### 6.1 Adminroutinginkonsistenser

Under projektet skapades routing-mönster som inte var helt konsekventa. Delar av koden navigerade till `/admin/products/[id]` (plural) medan den faktiska rutten är `/admin/product/[id]` (singular), vilket ledde till 404-fel vid klick på redigera- och visningsknapparna i admin-gränssnittet. Problemet dokumenterades och åtgärdades delvis inför demo, men illustrerar en typ av teknisk skuld som uppstår när flera delar av systemet utvecklas parallellt utan en gemensam routingstandard.

### 6.2 Produktmodal med hårdkodad platshållartext

Under en period visade produktmodalens beskrivningsfält en hårdkodad platshållartext för alla produkter – oavsett vad som faktiskt sparats i databasen. Detta berodde på att `{product.description}` av misstag ersatts med en statisk textsträng. Felet hade hög synlighet (alla produkter såg identiska ut) och korrigerades som en del av demo-förberedelserna.

### 6.3 Bildgalleri i admin visade upprepade bilder

Bildgalleriet i admin-modalens produktvy fylldes med `Array(4).fill(product.img_url)` – det vill säga samma bild upprepades fyra gånger – istället för att hämta faktiska bilder från `product_images`-tabellen. Den korrekta lösningen (att göra en join-query mot `product_images`) fanns redan implementerad i den publika produktsidan, men hade inte speglas till admin-vyn.

### 6.4 Betalningsintegration – ej fullständigt testad

Stripe-integrationen är konfigurerad och API-routen skapar korrekta checkout-sessioner, men betalningsflödet testades aldrig med riktiga kort eller en fullständig end-to-end-testning. Adressformuläret i kassan saknar fullständiga inputfält och checksidan är inte byggd för att hantera Stripes webhook-svar för orderbekräftelse. I nuläget simuleras ett lyckat köp i demoläge.

### 6.5 Orphaned bilder i Cloudinary

Eftersom vi saknar automatisk borttagning av bilder från Cloudinary när en produkt raderas ur databasen, ackumuleras bildfilerna i Cloudinary-lagret. Detta är inte synligt för slutanvändaren men innebär en operativ brist och onödig lagringskostnad på sikt.

### 6.6 Sök- och filtreringsfunktionalitet

Produktfiltrering och sök implementerades inte inom projektets tidsram. För en butik med ett litet och kurerat sortiment (vintage-plagg, ett i taget) bedömdes detta som acceptabelt i ett första skede, men vore en naturlig nästa iteration.

### 6.7 Deprecated fält kvarstod längre än önskat

Fältet `designer` i produkttabellen fasades ut när vi gick över till kategorisystemet, men referenser till fältet kvarstod i UI:t längre än planerat och visade tomma värden för alla produkter. Likaså det gamla `img_url`-fältet på `article`-tabellen existerar parallellt med `product_images`-tabellen, vilket skapade viss förvirring i koden kring vilket bildkälla som ska ha företräde.

---

## 7. Diskussion och reflektion

### 7.1 Kravuppfyllelse

Kärnkraven – en funktionell webbshop och ett skräddarsytt CMS – är uppfyllda till sin grundstruktur. Produkter kan skapas, redigeras och visas. Innehåll på statiska sidor kan uppdateras av en adminanvändare utan teknisk bakgrund. Varukorgen fungerar och kopplar till Stripe.

De krav som inte uppfyllts fullt ut handlar framför allt om betalningsflödets slutsteg, komplett sök/filter och en sömlös CRUD-upplevelse i admin-gränssnittet utan routingproblem.

### 7.2 Val av eget CMS vs. headless CMS

Beslutet att bygga ett eget CMS istället för att använda en befintlig headless CMS-lösning (t.ex. Sanity, Contentful) var medvetet. Ett färdigt system hade inneburit snabbare leverans men också en extern beroende och potentiellt ett gränssnitt som inte är optimalt för JOJO Studios specifika arbetsflöde. Genom att bygga eget fick vi full kontroll över vilka fält som finns, hur formulären ser ut och hur data struktureras – på bekostnad av mer implementationstid.

I efterhand kan vi konstatera att ett headless CMS troligen hade räckt för innehållshanteringen (statiska sidor, artiklar), medan produkthanteringen med sina specifika krav (hierarkiska kategorier, dynamiska måttfält, Cloudinary-integration) ändå hade krävt en skräddarsydd lösning.

### 7.3 Teknisk skuld och iterativ utveckling

Projektet genomgick flera schemamigrationer (7 stycken) allt eftersom kraven förfinades – från enkel enumbaserad kategorisering till ett relationsbaserat system med JSONB-mått. Varje migration innebär en risk och ett underhållsbehov. Att dokumentera dessa steg noggrant via migrationsscript och PRD:er var viktigt för att hålla ordning och kunna återskapa databasläget.

### 7.4 Nästa steg

Naturliga nästa iterationer för projektet är:

1. Fullständig Stripe-integration med webhook-hantering och orderbekräftelse via e-post.
2. Produktfiltrering och sökning på shopsidan.
3. Automatisk bildrensning i Cloudinary vid produktradering.
4. Möjlighet att hyra produkter (rental-flöde), som identifierades som ett framtida krav.
5. Ordningshantering i admin – möjlighet att se och hantera lagda orders.

---

## 8. Slutsats

Projektet resulterade i en funktionell webbplattform för JOJO Studio bestående av en webbshop och ett skräddarsytt CMS. Tekniska val som Next.js App Router, Supabase och Cloudinary visade sig passa väl för projektets krav. De utmaningar som uppstod – routinginkonsistenser, hårdkodad platshållardata och ofullständig betalningsintegration – är av den typ som är vanliga i iterativ webbutveckling och hanterades successivt under projekttiden. Grunden för en skalbar och förvaltningsbar plattform är lagd.

---

*Utkast – [Datum]*
