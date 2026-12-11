# Plan: Mijn Koffiehoek (Specialty Coffee Logboek)

## Idee
Mijn app helpt thuisbarista's en koffieliefhebbers om gekochte koffiebonen en zetrecepten bij te houden, zodat ze hun lekkerste kop koffie eenvoudig kunnen herhalen en vergelijken.

## Gebruikers en rollen
- Eerst voor mezelf en een kleine groep bevriende thuisbarista's.
- Elke gebruiker heeft een eigen account en ziet alleen zijn eigen bonen en recepten.
- Geen beheerder (admin) in versie 1.
- Toestel: vooral smartphone, mobile-first, naast de koffiemachine of molen.

## Ambitie
- Hobbyproject om te leren bouwen met AI.
- Recepten delen met een paar vrienden. Niet bedoeld om te verkopen.
- Daarom vanaf het begin individuele accounts via Supabase Auth.

## Versie 1 (moet)
- Account aanmaken en inloggen met e-mailadres en wachtwoord.
- Bonen toevoegen en beheren: naam, branderij, herkomst, smaaktonen.
- Zetrecept vastleggen: zetmethode, maalgraad, ratio, doorlooptijd, score van 1 tot 5 sterren en notitie.
- Recepten delen via een link, met de mogelijkheid om een recept te kopiëren.

## Zou mooi zijn
- Zoeken op naam of branderij, en sorteren op score.
- Favorietenfilter: alleen bonen met 5 sterren tonen.
- Recept kopiëren als sjabloon voor een nieuwe zetbeurt (eigen recepten).

## Later (parkeerlijst)
- AI-etiketscan via de Anthropic API (foto van de verpakking uitlezen). **Nu al voorbereiden** via gestructureerde gegevens.
- Live timer in het scherm tijdens het zetten.
- Visueel smaakwiel met aroma- en smaakprofielen.
- Recepten delen met meer dan een paar vrienden, of met openbare zichtbaarheid. **Nu al voorbereiden** via user_id-koppeling.

## Nooit
- Gebruikers zien nooit gegevens of notities van andere gebruikers, behalve via een gedeelde link (zie Gegevens).
- Geen verkoop- of e-commercemodule voor koffiebonen.
- Geen onbeperkte AI-calls: maximaal 5 AI-scans per gebruiker per dag, zodra de scan er is.
- Geen geheime API-sleutels of Supabase-sleutels in de frontend-code of op GitHub.

## Gegevens
Supabase met Row Level Security (RLS) op alle tabellen, met de regel `auth.uid() = user_id`.

**Tabel bonen**
- id: UUID, verplicht, automatisch
- user_id: UUID, verplicht, eigenaar (verwijst naar auth.users)
- naam: tekst, verplicht
- branderij: tekst, optioneel
- herkomst: tekst, optioneel
- smaaktonen: tekst, optioneel
- created_at: timestamp, verplicht

**Tabel recepten**
- id: UUID, verplicht
- user_id: UUID, verplicht, eigenaar
- naam: tekst, verplicht. Het recept houdt zijn naam, ook als de boon verdwijnt.
- bonen_id: UUID, optioneel. Verwijst naar bonen.id. Bij verwijderen van een boon blijft het recept bewaard, zonder koppeling.
- zetmethode: tekst, verplicht (bijv. Espresso, V60, Aeropress)
- maalgraad: tekst, verplicht
- ratio: tekst, optioneel (bijv. 1:15)
- doorlooptijd: integer in seconden, optioneel
- score: integer 1 tot 5, verplicht bij eigen recepten
- notitie: tekst, optioneel
- deellink: unieke, willekeurige code, optioneel. Zolang die er is, is het recept zichtbaar zonder inloggen.
- created_at: timestamp, verplicht

**Profiel (per gebruiker)**
- weergavenaam: tekst, optioneel. Alleen zichtbaar op een gedeeld recept. Gebruiker mag anoniem blijven.

**Delen**
- Een deellink is alleen-lezen en werkt zonder inloggen.
- De link blijft werken tot het recept verwijderd wordt. Er is geen optie om een link in te trekken.
- Op een gedeeld recept zijn zichtbaar: recept, boon, jouw score en notitie, en optioneel je weergavenaam. Nooit je e-mailadres.

**Kopiëren**
- Een vriend moet ingelogd zijn om een recept te kopiëren.
- De kopie krijgt een eigen boon-rij en een eigen recept-rij onder het account van de vriend.
- De kopie bevat recept en boon, maar niet jouw score en notitie.
- De kopie blijft gekoppeld aan het origineel: als het origineel verwijderd wordt, verdwijnt de kopie ook. Wijzigingen die de vriend aan zijn kopie maakt, blijven bij zijn kopie.

## Schermen en gebruikersverhalen
- Als thuisbarista wil ik direct na het zetten mijn maalgraad en zettijd opslaan, zodat ik mijn lekkerste kop koffie later exact kan herhalen.
- Als thuisbarista wil ik bij mijn koffiemachine snel bewaarde bonen doorzoeken, zodat ik meteen weet welke molenstand het beste werkte.
- Schermen:
  1. Aanmelden en inloggen: e-mailadres en wachtwoord
  2. Mijn Koffiehoek (hoofdscherm): overzicht van bonen, sortering op score, knop "+ Nieuw Recept"
  3. Nieuw Recept en Boon: formulier voor boon en zetparameters, met bewaarknop
  4. Recept Detail: recept, boon, historische recepten van die boon, score en notitie, bewerken of verwijderen, en de deelknop

## Huisstijl
- Naam: Mijn Koffiehoek
- Sfeer: ambachtelijk, warm, rustig en overzichtelijk
- Kleuren:
  - Espresso Bruin #3E2723: hoofdkleur voor navigatie en koppen
  - Crema Goud #D4A373: accentkleur voor knoppen en actieve elementen
  - Warm Papier #FAEDCD: achtergrond
  - Donkerbrons #1C1917: tekst
- Lettertypes: Playfair Display voor titels, Inter voor broodtekst en getallen
- Toon: informeel ("je"), helder en vriendelijk
- Ontwerp eerst voor de smartphone, met grote knoppen

## Tools
Claude Code, GitHub, Vercel, Supabase, Anthropic API

## Aandachtspunten en risico's
- Te groot beginnen: de moet-lijst is de grootste zorg. Schrap eerst als het te veel wordt.
- Geen geheime sleutels op GitHub.
- RLS controleren bij het aanmaken van elke tabel, zodat data tussen accounts niet lekt.
- Testen op de smartphone, en laat minstens één vriend de app testen voordat je recepten met een groep deelt.
- AI-kosten: vanaf de AI-scan geldt de limiet van 5 per dag per gebruiker.
- Privacy: een weergavenaam is een persoonsgegeven onder de AVG. Bewaar alleen wat nodig is.
- Kopie zonder score: het veld score moet voor gekopieerde recepten leeg mogen zijn.
- Afhankelijkheid van gratis accounts (Supabase, Vercel): weet wat er gebeurt als een limiet bereikt is.
- Perfectionisme: eerst de moet-lijst afbouwen, daarna de vormgeving.

## Open vragen
- Wat ziet een vriend als het origineel verwijderd wordt? Nog niet beslist: een melding, of stilletjes verdwijnen.
- Wat te doen als een gratis limiet bereikt is of een dienst zijn gratis plan stopt? Terugvaloptie nog niet gekozen.
- Hoe lang blijft een gedeelde link werken? Nu: tot het recept verwijderd wordt.
