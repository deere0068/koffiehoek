# Plan: Mijn Koffiehoek (Specialty Coffee Logboek)

## Idee
Mijn app helpt thuisbarista's en koffieliefhebbers om gekochte koffiebonen en bereidingsrecepten bij te houden, zodat ze hun lekkerste kop koffie eenvoudig kunnen reproduceren en vergelijken.

De app lost het probleem op dat smaak- en zetinstellingen (zoals maalgraad, zettijd en waterverhouding) nu vaak op losse blaadjes of in het geheugen verloren gaan. Ten opzichte van algemene opslag-apps biedt deze app een gestroomlijnde invoer die specifiek is afgestemd op de stappen van specialty coffee.

## Gebruikers en rollen
- **Doelgroep**: Thuisbarista's, hobbyisten en liefhebbers van specialty coffee.
- **Gebruikskcontext**: Voornamelijk op de smartphone (mobile-first), direct naast de koffiemachine of espressomolen tijdens het koffiezetten.
- **Rollen in Versie 1**: 
  - **Ingelogde gebruiker**: Kan eigen koffiebonen en recepten toevoegen, bekijken, bewerken en verwijderen. Elke gebruiker heeft een afgeschermde omgeving.
  - **Geen beheerder (admin)** vereist in Versie 1.

## Ambitie
Het project start als een persoonlijk hobbyproject voor mezelf en een kleine groep bevriende thuisbarista's. Omdat de wens bestaat om in de toekomst recepten uit te wisselen of de app eventueel breder beschikbaar te maken, worden vanaf de start individuele accounts met beveiliging via Supabase ingericht.

## Versie 1 (moet)
De eerste versie (MVP) beperkt zich tot maximaal vijf haalbare functionaliteiten:
1. **Accountregistratie & Inloggen**: Veilig aanmelden met e-mailadres en wachtwoord via Supabase Auth.
2. **Koffiebonen Beheren**: Toevoegen van een zak koffiebonen met de naam, branderij, herkomst en smaaktonen.
3. **Zetrecept Loggen**: Vastleggen van een zetbeurt gekoppeld aan een specifieke boon (inclusief zetmethode, maalgraad, ratio en doorlooptijd).
4. **Beoordeling & Notitie**: Een score van 1 tot 5 sterren en korte proefnotities toevoegen aan een recept.
5. **Overzicht & Zoeken**: Een centrale lijst van bewaarde bonen en recepten, doorzoekbaar op naam of branderij en sorteerbaar op score.

## Zou mooi zijn
- **Recept Kopiëren**: Een knop om snel een vorig succesvol recept als sjabloon te gebruiken voor een nieuwe zetbeurt.
- **Favorieten Filter**: Met één klik filteren op bonen met een 5-sterrenbeoordeling.

## Later (parkeerlijst)
De volgende functies worden bewaard voor toekomstige versies. Waar nodig wordt in Versie 1 de technische basis al gelegd:
- **AI-Etiketscan (Anthropic API / Claude Vision)**: Automatisch uitlezen van zakken koffiebonen via een foto van de verpakking. *(Nu al voorbereiden: gestructureerde databasestructuren)*.
- **Geïntegreerde Live Timer**: Een ingebouwde chronometer in het scherm om de doorlooptijd live te klokken tijdens het zetten.
- **Recepten Delen**: Gegevens en beste zetmethodes uitwisselen tussen gebruikers. *(Nu al voorbereiden: unieke `user_id` koppeling per record)*.
- **Visueel Smaakwiel**: Grafische weergave van aroma- en smaakprofielen.

## Nooit
- **Geen openbare gegevens van derden in Versie 1**: Gebruikers zien uitsluitend hun eigen ingevoerde gegevens.
- **Geen commerciële verkoop of e-commerce**: Geen verkoop- of bestelmodules voor koffiebonen.
- **Geen onbeperkte AI-calls**: Maximaal 5 AI-scans per gebruiker per dag zodra AI wordt toegevoegd.
- **Geen geheime sleutels in de frontend**: API-keys en Supabase service-sleutels worden nooit openbaar in de code geplaatst.

## Gegevens

### Databankschema (Supabase / PostgreSQL)

#### Tabel: `bonen`
Bewaart informatie over de gekochte zakken koffiebonen.

| Veld | Type | Verplicht | Eigenaar / Omschrijving |
| :--- | :--- | :--- | :--- |
| `id` | UUID | Ja | Primaire sleutel (automatisch gegenereerd) |
| `user_id` | UUID | Ja | Vreemde sleutel naar `auth.users` (eigenaar) |
| `naam` | Tekst | Ja | Naam van de koffiebonen (bijv. "Yirgacheffe") |
| `branderij` | Tekst | Nee | Naam van de koffiebranderij |
| `herkomst` | Tekst | Nee | Land of regio van herkomst |
| `smaaktonen` | Tekst | Nee | Beschrijving van smaakprofiel |
| `created_at` | Timestamp | Ja | Datum en tijd van toevoegen |

#### Tabel: `recepten`
Bewaart de specifieke instellingen en uitkomsten per zetbeurt.

| Veld | Type | Verplicht | Eigenaar / Omschrijving |
| :--- | :--- | :--- | :--- |
| `id` | UUID | Ja | Primaire sleutel (automatisch gegenereerd) |
| `bonen_id` | UUID | Ja | Vreemde sleutel naar `bonen.id` |
| `user_id` | UUID | Ja | Vreemde sleutel naar `auth.users` (eigenaar) |
| `zetmethode` | Tekst | Ja | Methode (bijv. Espresso, V60, Aeropress) |
| `maalgraad` | Tekst | Ja | Stand van de koffiemolen |
| `ratio` | Tekst | Nee | Verhouding koffie tot water (bijv. "1:15") |
| `doorlooptijd` | Integer | Nee | Doorlooptijd in seconden |
| `score` | Integer | Ja | Beoordeling van 1 tot 5 sterren |
| `notitie` | Tekst | Nee | Smaaknotitie of opmerking |
| `created_at` | Timestamp | Ja | Datum en tijd van zetbeurt |

#### Relaties & Beveiliging
- **Eén-op-veel relatie (1:N)**: Één record in `bonen` heeft meerdere gerelateerde records in `recepten`.
- **Row Level Security (RLS)**: Is ingesteld op beide tabellen met de regel `auth.uid() = user_id`, zodat gebruikers alleen hun eigen data kunnen lezen en schrijven.

## Schermen en gebruikersverhalen

### Gebruikersverhalen (User Stories)
1. **Recept vastleggen**: *"Als thuisbarista wil ik direct na het zetten mijn maalgraad en zettijd opslaan, zodat ik mijn lekkerste kop koffie later exact kan herhalen."*
2. **Snel raadplegen**: *"Als thuisbarista wil ik bij mijn koffiemachine snel bewaarde bonen doorzoeken, zodat ik meteen weet welke molenstand het beste werkte."*
3. **Filteren op kwaliteit**: *"Als thuisbarista wil ik mijn koffies beoordelen met sterren, zodat ik mijn topnoteringen direct bovenaan kan terugvinden."*

### Schermenoverzicht
1. **Aanmeld- & Inlogscherm**: Eenvoudige formulierinvoer voor e-mailadres en wachtwoord.
2. **Mijn Koffiehoek (Hoofdscherm)**: 
   - Overzicht van opgeslagen bonen en meest recente recepten.
   - Zoekbalk bovenaan en sorteerknop op score.
   - Prominente actieknop "+ Nieuw Recept".
3. **Nieuw Recept & Boon (Invoerscherm)**: 
   - Gecombineerd formulier voor bonengegevens en zetparameters.
   - Duidelijke opslagknop met directe terugkoppeling.
4. **Recept Detailscherm**:
   - Uitgebreide weergave van een boon met historische recepten, scores en opties voor bewerken of verwijderen.

## Huisstijl
- **Naam**: Mijn Koffiehoek
- **Sfeer**: Ambachtelijk, warm, rustig en overzichtelijk.
- **Kleurenpalet**:
  - **Hoofdkleur**: Espresso Bruin (`#3E2723`) – voor navigatiebars en primaire koppen.
  - **Accentkleur**: Crema Goud (`#D4A373`) – voor knoppen, highlights en actieve elementen.
  - **Achtergrond**: Warm Papier / Crème (`#FAEDCD`) – voor een zachte, ambachtelijke uitstraling.
  - **Tekstkleur**: Donkerbrons (`#1C1917`) – voor goed leesbare contrasttekst.
- **Typografie**:
  - **Titels**: *Playfair Display* (Google Fonts) – klassiek en kwaliteitsvol.
  - **Broodtekst & Getallen**: *Inter* of *Roboto* (Google Fonts) – strak en goed leesbaar op mobiel.
- **Toon**: Informeel ("je"), helder en vriendelijk.

## Tools
Het project wordt ontwikkeld met de vastgelegde tech stack uit de cursus:
- **Claude Code**: AI-assistent voor het schrijven en structureren van code.
- **GitHub**: Versiebeheer en opslag van de repository.
- **Vercel**: Hosting en automatische deployment van de webapplicatie.
- **Supabase**: Backend voor gebruikersauthenticatie en PostgreSQL databank.
- **Anthropic API**: Toekomstige integratie voor AI-etiketscans in Versie 2.

## Aandachtspunten en risico's
1. **MVP Bewaken**: Voorkom het toevoegen van te veel invoervelden in Versie 1 om de drempel voor dagelijks gebruik laag te houden.
2. **Mobile UX**: Zorg dat alle formulieren en knoppen geoptimaliseerd zijn voor touch-invoer op smartphones.
3. **Supabase RLS**: Controleer bij het aanmaken van tabellen direct of Row Level Security is ingeschakeld om te voorkomen dat data tussen accounts lekt.
4. **Omgevingsvariabelen**: Sla geheime API-keys op in Vercel environment variables (`.env`) en plaats ze nooit in GitHub commit history.

## Open vragen
- **Vaste keuzelijst vs. vrije tekst**: Moet de zetmethode (Espresso, V60, Aeropress) in Versie 1 een vaste keuzelijst zijn of een vrij tekstveld? *(Voorstel: vaste keuzelijst met een optie 'Overig')*.
- **Maalgraad weergave**: Hoe wordt maalgraad het beste vastgelegd gezien verschillen per molen? *(Voorstel: numerieke waarde of tekstveld)*.
