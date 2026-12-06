# ProDugnad: all texts

Every text in the app, the emails and the link previews, as of 22 November 2026, with screenshots from the test data (tap a picture to see it full size). Numbered so changes can be referred to ("#23 → …"). Words in *italics* are filled in by the app; the examples use Ola Hansen, Emma, Kari Nordmann and Ready G2018.

## A. Friend order page (`/k/…`), the page most people see

<p><a href="screenshots/a-bestillingsside.jpg"><img src="screenshots/a-bestillingsside.jpg" width="230" alt="Bestillingssiden" title="Bestillingssiden"></a> <a href="screenshots/a-din-bestilling-tidligere.jpg"><img src="screenshots/a-din-bestilling-tidligere.jpg" width="230" alt="Tidligere bestilling på samme telefon (A19)" title="Tidligere bestilling på samme telefon (A19)"></a> <a href="screenshots/a-kvittering-firma.jpg"><img src="screenshots/a-kvittering-firma.jpg" width="230" alt="Kvittering til firma (A22)" title="Kvittering til firma (A22)"></a></p>

<sub>Bestillingssiden · Tidligere bestilling på samme telefon (A19)</sub>

| # | Where | Text |
|---|---|---|
| A1 | Top, next to the logo | *Foreldre og supportere av Ready G2018* |
| A2 | Title | *Kaffesalg høsten 2026* |
| A3 | Under the title | Du bestiller via **Ola Hansen**, forelder til Emma |
| A4 | Under that | *Alt overskudd går til cupavgifter og reiser for laget i 2027* |
| A6 | Above the products | Bestill innen 20. november 2026 |
| A7 | Product card | *Kaffe, filtermalt 500 g* / *Mellomristet, fra lokal brenner* (the description can have **fet**, *kursiv* and bullet points) / *120 kr* · with a stock limit: *3 igjen* (10 or fewer left) or **Utsolgt** (the + button greyed out); the + stops at what's left |
| A24 | Error, someone bought the last ones meanwhile (the page then reloads the stock and lowers the basket) | Det er bare 3 igjen av *Kaffe* · *Kaffe* er utsolgt |
| A8 | Total box | Totalt |
| A9 | Name field | Fornavnet ditt |
| A10 | Button | Bestill |
| A11 | Fold-out under the button (hidden when A22 is ticked) | Vil du ha bekreftelse på e-post? |
| A12 | Inside it | E-post (valgfritt) |
| A22 | Tick box above the button | Jeg trenger kvittering · when ticked: Navn på kvitteringen (hint: Organisasjon eller firma) · E-post (hint: Kvitteringen kommer som PDF på e-post når betalingen er registrert), both required · Errors: Skriv inn navnet som skal stå på kvitteringen · Skriv inn e-posten kvitteringen skal sendes til · Navnet på kvitteringen kan ha høyst 80 tegn |
| A23 | Thank-you card, when A22 was ticked | Kvitteringen kommer som PDF på e-post når *Ola* har registrert betalingen |
| A13 | Privacy notice | Personvern: *Foreldre og supportere av Ready G2018* lagrer fornavnet ditt (og e-post og navn på kvitteringen hvis du oppgir det) bare for å levere varene og holde orden på betalingen. Opplysningene slettes etter dugnaden |
| A14 | Error, no name | Skriv inn fornavnet ditt |
| A15 | Error, no products | Velg minst én vare |
| A16 | Ordering closed (deadline) | Fristen for å bestille har gått ut |
| A17 | Ordering closed (locked) | Bestillingen er stengt fordi varene er bestilt fra leverandøren |
| A18 | Ordering closed (finished) | Dugnaden er avsluttet |
| A21 | Logged-in parent on their own link (bar at the top) | **Dette er din bestillingsside**, slik vennene dine ser den · ← Tilbake til mine bestillinger |
| A19 | Earlier order on this phone | Din bestilling **K7**: betaling ikke registrert ennå / betalt / på vei / levert · Se → |
| A20 | Wrong link | Fant ikke denne lenken. Sjekk at du har hele lenken |

## B. After ordering

<p><a href="screenshots/b-etter-bestilling.jpg"><img src="screenshots/b-etter-bestilling.jpg" width="230" alt="Etter bestilling" title="Etter bestilling"></a></p>

<sub>Etter bestilling</sub>

| # | Where | Text |
|---|---|---|
| B1 | Heading | Takk for støtten, Kari! |
| B2 | Payment | Vipps **240 kr** til **Ola Hansen** |
| B3 | Number + button (only the number can be copied) | **+47 912 34 568** · Kopier / Kopiert ✓ |
| B4 | Message | Skriv **K7** i meldingen |
| B5 | Small links | Se bestillingen · Bestill mer |

## C. Order status page (`/status/…`)

<p><a href="screenshots/c-status.jpg"><img src="screenshots/c-status.jpg" width="230" alt="Statussiden" title="Statussiden"></a> <a href="screenshots/c-status-betalt.jpg"><img src="screenshots/c-status-betalt.jpg" width="230" alt="Statussiden når bestillingen er betalt (C9)" title="Statussiden når bestillingen er betalt (C9)"></a> <a href="screenshots/c-kvittering.jpg"><img src="screenshots/c-kvittering.jpg" width="230" alt="Kvitteringen (C10)" title="Kvitteringen (C10)"></a></p>

<sub>Statussiden · Betalt, med lenke til kvitteringen · Kvitteringen</sub>

| # | Where | Text |
|---|---|---|
| C1 | Title + status line | Bestilling K7 · Status: betaling ikke registrert ennå / betalt / på vei / levert / avbestilt |
| C2 | Under the title | Kari, bestilt 7. november 2026 via Ola Hansen, forelder til Emma |
| C4 | List | 2 × *Kaffe, filtermalt 500 g* · Totalt |
| C8 | Payment (only while unpaid), same as B | Vipps **240 kr** til **Ola Hansen** · **+47 912 34 568** · Kopier · Skriv **K7** i meldingen |
| C9 | Card (only once paid) | Kvittering · Kvitteringen er også sendt på e-post (when asked for) · Last ned kvittering (PDF) (error: Kunne ikke lage kvitteringen. Prøv igjen litt senere) · Se kvitteringen |
| C13 | Receipt asked for, not paid yet | Du får kvitteringen til *Nordlys Regnskap AS* som PDF på e-post når *Ola* har registrert betalingen |
| C5 | Link | Til bestillingssiden → |
| C7 | Progress bar | Not shown to friends (only parents and admins: *bar* · **18 400 kr** til laget · Mål: **30 000 kr**) |
| C6 | Wrong link | Fant ikke bestillingen. Sjekk at du har hele lenken |

### Receipt page (`/kvittering/…`, only once paid; same content as email K3)

| # | Where | Text |
|---|---|---|
| C10 | Receipt | *organizer label* · **KVITTERING** · Bestilling K7 · 25. november 2026 · Selger: **Ola Hansen**, +47 912 34 568, Dugnad til inntekt for *Ready Bandy G2018* (team name, else organizer label) · Kjøper: **Nordlys Regnskap AS**, Bestilt av Kari (or just **Kari**) · 2 × *Kaffe, filtermalt 500 g* à 120 kr · Totalt · Betalt med Vipps 25. november 2026 · Ikke MVA-pliktig (privatsalg / dugnad) · *Kaffesalg* er organisert av *…*, ikke av klubben direkte · *purpose* |
| C11 | Below | Last ned kvittering (PDF) · Skriv ut · Til bestillingen → |
| C12 | Not paid yet | Kvitteringen kommer når betalingen er registrert · Til bestillingen → |

## D. Shown at the bottom of public pages (transparency)

<p><a href="screenshots/d-apenhet.jpg"><img src="screenshots/d-apenhet.jpg" width="230" alt="Åpenhet nederst på siden" title="Åpenhet nederst på siden"></a></p>

<sub>Åpenhet nederst på siden</sub>

| # | Where | Text |
|---|---|---|
| D1 | Organizer | Salget er organisert av **Foreldre og supportere av Ready G2018**, ikke av klubben direkte |
| D2 | Admins (parent page only, not shown to friends) | Ansvarlige: Kari Nordmann (kasserer), +47 912 34 567, Martin P. (koordinator) |
| D3 | Purpose | *Alt overskudd går til …* |
| D4 | Per product | 50 kr av hver Kaffe, filtermalt 500 g på 120 kr går til laget |
| D5 | When finished | *The closing message, see I13* |
| D6 | Footer on every page | ProDugnad er helt gratis. Hele overskuddet går til laget · Vi har også laget **Substitutor** for rettferdige bytter |

## E. Login and sign-up

<p><a href="screenshots/e-forside.jpg"><img src="screenshots/e-forside.jpg" width="230" alt="Forside (ikke innlogget)" title="Forside (ikke innlogget)"></a> <a href="screenshots/e-logg-inn.jpg"><img src="screenshots/e-logg-inn.jpg" width="230" alt="Logg inn" title="Logg inn"></a> <a href="screenshots/e-logg-inn-kode.jpg"><img src="screenshots/e-logg-inn-kode.jpg" width="230" alt="Etter at koden er sendt" title="Etter at koden er sendt"></a> <a href="screenshots/e-bli-med-for-innlogging.jpg"><img src="screenshots/e-bli-med-for-innlogging.jpg" width="230" alt="Påmelding før innlogging" title="Påmelding før innlogging"></a> <a href="screenshots/e-bli-med-skjema.jpg"><img src="screenshots/e-bli-med-skjema.jpg" width="230" alt="Påmelding etter innlogging" title="Påmelding etter innlogging"></a></p>

<sub>Forside (ikke innlogget) · Logg inn · Etter at koden er sendt · Påmelding før innlogging · Påmelding etter innlogging</sub>

| # | Where | Text |
|---|---|---|
| E1 | Front page (logged out) | Et enkelt verktøy for dugnader i barne- og ungdomsidrett. Har du fått en bestillingslenke fra en forelder, åpner du den lenken direkte |
| E2 | Front page button | Logg inn som forelder eller admin |
| E3 | Login title | Logg inn |
| E4 | Login text | For foreldre og administratorer. Du får en kode på e-post, ikke noe passord |
| E5 | Field | E-post |
| E6 | Button | Send meg en innloggingskode |
| E7 | After sending | Vi har sendt en e-post til *ola@…*. Skriv inn koden fra e-posten her |
| E8 | Code field | Kode fra e-posten |
| E9 | Button | Logg inn |
| E10 | Link | Feil e-post, eller ingen e-post? Prøv igjen |
| E11 | Error, wrong code | Koden stemmer ikke, eller den er for gammel. Prøv igjen eller be om en ny |
| E12 | Error, too soon | Vent litt før du ber om en ny kode |
| E13 | Error, email failed | Klarte ikke å sende e-posten akkurat nå. Prøv igjen om litt, eller kontakt de ansvarlige |
| E14 | Sign-up title | Bli med som selger: *Kaffesalg* |
| E15 | Sign-up, deadline | Bestillingsfrist 20. november 2026 |
| E16 | Sign-up, before login | Først logger du inn med e-posten din. Du får en kode, ikke noe passord |
| E17 | Field + hint | Navnet ditt · Vennene dine ser dette når de betaler |
| E18 | Field + hint | Mobilnummer (Vipps) · Vises til de som bestiller, så de kan vippse deg |
| E19 | Field + hint | Barnets fornavn · Vises som «forelder til …» |
| E20 | Under the fields | Innlogget som *ola@…* |
| E21 | Button | Bli med |
| E22 | Wrong link | Fant ikke denne påmeldingslenken |
| E23 | Logged in, no campaign | Du er ikke med i noen dugnad ennå. Be en av de ansvarlige om påmeldingslenken |
| E24 | Several campaigns | Hei, Ola! · Mine bestillinger (Emma) → |
| E25 | Button | Logg ut |

## F. Parent page (`/forelder/…`)

<p><a href="screenshots/f-forelderside.jpg"><img src="screenshots/f-forelderside.jpg" width="230" alt="Forelderside" title="Forelderside"></a> <a href="screenshots/f-delingskort.jpg"><img src="screenshots/f-delingskort.jpg" width="230" alt="Forhåndsvisning av lenken" title="Forhåndsvisning av lenken"></a> <a href="screenshots/f-qr-kode.jpg"><img src="screenshots/f-qr-kode.jpg" width="230" alt="QR-kode" title="QR-kode"></a> <a href="screenshots/f-forelderside-varer-sendt.jpg"><img src="screenshots/f-forelderside-varer-sendt.jpg" width="230" alt="Etter at varene er sendt og betalt" title="Etter at varene er sendt og betalt"></a> <a href="screenshots/f-beskjed-oppgjor.jpg"><img src="screenshots/f-beskjed-oppgjor.jpg" width="230" alt="Forelderside for barn uten innlogging, med beskjed om oppgjør" title="Forelderside for barn uten innlogging, med beskjed om oppgjør"></a></p>

<sub>Forelderside · Forhåndsvisning av lenken · QR-kode · Etter at varene er sendt og betalt</sub>

| # | Where | Text |
|---|---|---|
| F0 | Top (follows Fremdrift) | **765 kr** til laget via deg · av 1 850 kr solgt · Hele dugnaden · *progress bar* · **2 280 kr** til laget · Mål: **12 000 kr** |
| F0b | Seller without login (seen by admins) | Uten innlogging: admin legger inn bestillinger og betalinger for *Sara*, og bestillingslenken er slått av *(no link and share boxes, no «Venner ser navnet ditt …»)* |
| F1 | Box title | Din bestillingslenke |
| F2 | Buttons (one row) | Kopier · Åpne · QR |
| F3 | QR print heading | *Kaffesalg* – bestill via *Ola Hansen* · Skriv ut |
| F4 | Box title | Del med venner og familie |
| F5 | Choice | Kort (SMS) · Lang (Facebook) |
| F6 | Buttons | Del · Kopier / Kopiert ✓ |
| F6b | Under the share text | *a chat card with the link, picture, title and text as Messenger/WhatsApp show it* · Slik ser lenken ut når den deles |
| F7 | Shown 3 days before deadline | Påminnelse om fristen |
| F8 | Box title | Oppgjør med de ansvarlige |
| F8b | Under the title | *the admins' «Beskjed om oppgjør» from Oppsett (I20), line breaks kept; nothing when empty).* Default: Du trenger ikke vippse de ansvarlige før varene deles ut |
| F9 | Rows | Totalt bestilt via deg · Betalt til admin · Gjenstår · Ubetalt fra venner |
| F10 | Vipps (same as B) | Vipps **1 440 kr** til **Kari Nordmann** · **+47 912 34 567** · Kopier · Skriv **D-1** i meldingen |
| F11 | Under it | Du kan betale samlet eller i flere deler; skriv D-1 i meldingen hver gang |
| F12 | Paid too much | Du har betalt 200 kr for mye. Ta kontakt med de ansvarlige |
| F13 | Payments list | 7. november 2026: 1 440 kr registrert |
| F14 | List title + buttons | Bestillinger (4) · Pakkeliste · + Ny |
| F15 | Filter | Alle · Ubetalt · Ikke levert |
| F16 | Empty list | Ingen bestillinger her ennå |
| F17 | Order row | K7 · Kari / 2 × *Kaffe…* / 240 kr / 2 stk |
| F18 | Order row tags | Egen · Ekstra · via lenken |
| F19 | Order row actions | Betalt · Levert · Påminnelse · Gi til venn · Endre |
| F20 | Bottom | Venner ser navnet ditt og nummeret +47 912 34 568 når de bestiller. Svarer de på en e-post fra appen, går svaret til e-postadressen din. Betalingskoden din til admin er D-1 |
| F21 | Locked | Bestillingene er låst. Varene er bestilt fra leverandøren. Du kan fortsatt krysse av betalt og levert |
| F22 | Finished | Dugnaden er avsluttet |
| F23 | Goods sent | Varene dine er sendt fra de ansvarlige (7. november 2026) |
| F24 | Error | Fant ikke denne dugnaden for deg |

## G. Parent: new/edit order, give extra stock, packing list

<p><a href="screenshots/g-ny-bestilling.jpg"><img src="screenshots/g-ny-bestilling.jpg" width="230" alt="Ny bestilling" title="Ny bestilling"></a> <a href="screenshots/g-gi-til-venn.jpg"><img src="screenshots/g-gi-til-venn.jpg" width="230" alt="Gi ekstra til venn" title="Gi ekstra til venn"></a> <a href="screenshots/g-pakkeliste.jpg"><img src="screenshots/g-pakkeliste.jpg" width="230" alt="Pakkeliste" title="Pakkeliste"></a></p>

<sub>Ny bestilling · Gi ekstra til venn · Pakkeliste</sub>

| # | Where | Text |
|---|---|---|
| G1 | Title | Ny bestilling / Endre K7 |
| G2 | Type buttons + hints | Venn: Bestilling fra venner, familie eller på døra · Egen: Til din egen husholdning · Ekstra: Lager du selger senere |
| G3 | Field | Fornavn på vennen |
| G4 | Tick box | Allerede betalt |
| G5 | Field + hint | Notat (valgfritt) · For eksempel adresse eller når du skal levere |
| G6 | Buttons | Lagre · Slett bestillingen |
| G7 | Confirm | Slette denne bestillingen? |
| G8 | Locked | Bestillingene er låst. Bare admin kan endre nå |
| G9 | Give away, title | Gi bort fra K1 |
| G10 | Give away, text | Velg hvor mange som skal til en venn. De trekkes fra ekstrabestillingen, og totalen din endrer seg ikke |
| G11 | Give away, row | 5 igjen · 120 kr |
| G12 | Give away, button | Gi til vennen |
| G13 | Give away, error | Skriv inn fornavnet til vennen |
| G14 | Packing list (per venn, tick on the phone) | Pakkeliste · *Kaffesalg* · Ola Hansen · Emma (admins also see +47 912 34 568 · D-1) |
| G15 | Packing list sections | I posen fra de ansvarlige (12 stk) · 1 av 4 bestillinger pakket / Alt er pakket (4 bestillinger) · Trykk på en bestilling når den er pakket. Trykk igjen for å angre · Ingen varer ennå · Ingen bestillinger |
| G16 | Packing list row | Kari · K1 · 2 × Kaffe · 2 stk · betalt / ikke betalt, 240 kr |

## H. Admin: start page and Innstillinger

<p><a href="screenshots/h-administrasjon.jpg"><img src="screenshots/h-administrasjon.jpg" width="230" alt="Administrasjon" title="Administrasjon"></a> <a href="screenshots/h-innstillinger.jpg"><img src="screenshots/h-innstillinger.jpg" width="230" alt="Innstillinger" title="Innstillinger"></a> <a href="screenshots/h-personer.jpg"><img src="screenshots/h-personer.jpg" width="230" alt="Personer" title="Personer"></a></p>

<sub>Administrasjon · Innstillinger · Personer</sub>

| # | Where | Text |
|---|---|---|
| H1 | Title + link | Administrasjon · Innstillinger |
| H2 | Sections | Dugnader jeg er med på (*Kaffesalg* · Mine bestillinger (Sofie) →) · Dugnader jeg administrerer |
| H3 | Button | Ny |
| H4 | Campaign card | *Kaffesalg* · Frist 14. november 2026 / Ingen frist · Åpen / Låst / Avsluttet |
| H5 | Empty | Ingen dugnader ennå |
| H6 | Innstillinger, box title | Din profil |
| H7 | Text | Navnet og rollen din vises for de som får se «Ansvarlige og kontakt» (velges under Oppsett i hver dugnad; vanligvis bare foreldrene) |
| H8 | Fields | Navn · Rolle (For eksempel kasserer eller koordinator) · Telefon |
| H9 | Tick box | Vis telefonnummeret mitt sammen med navnet |
| H10 | Box title | Administratorer |
| H11 | Admin row | *Kari Nordmann* · kasserer · telefon skjult · *e-post* · Fjern |
| H12 | Field + hint | Legg til admin (e-post) · Personen får en e-post med lenke for å logge inn |
| H13 | Button + result | Legg til og send invitasjon · *ola@…* er lagt til og har fått en e-post / *ola@…* var allerede admin. Vi har sendt en ny e-post |
| H15 | Personer (/admin/personer) | Personer · Alle foreldre og admins, og hvem som er admin · 9 personer, 3 admins. Nye personer kommer hit når de melder seg på som selger, eller når du legger dem til som admin under Innstillinger · Søk på navn, e‑post eller telefon · Admin · kasserer · Deg · Selger i: *Kaffesalg* (Emma) · Ikke med i noen dugnad som selger · Gjør til admin · Fjern admin · Ingen treff |
| H16 | Personer, confirms | Gjøre *Ola Hansen* til admin? Admins ser og kan endre alle dugnader, og personen får en e‑post · Fjerne *Ola Hansen* som admin? Personen beholder bestillingene sine som selger · *Ola Hansen* er nå admin og har fått en e‑post · *Ola Hansen* er ikke lenger admin |
| H14 | Admin only | Denne siden er bare for administratorer |

## I. Admin: a campaign

<p><a href="screenshots/i-oversikt.jpg"><img src="screenshots/i-oversikt.jpg" width="230" alt="Oversikt" title="Oversikt"></a> <a href="screenshots/i-foreldre.jpg"><img src="screenshots/i-foreldre.jpg" width="230" alt="Foreldre per barn (åpnet)" title="Foreldre per barn (åpnet)"></a> <a href="screenshots/i-bestillinger.jpg"><img src="screenshots/i-bestillinger.jpg" width="230" alt="Bestillinger" title="Bestillinger"></a> <a href="screenshots/i-varer.jpg"><img src="screenshots/i-varer.jpg" width="230" alt="Varer" title="Varer"></a> <a href="screenshots/i-vare-endre.jpg"><img src="screenshots/i-vare-endre.jpg" width="230" alt="Endre vare med bilder" title="Endre vare med bilder"></a> <a href="screenshots/i-oppsett.jpg"><img src="screenshots/i-oppsett.jpg" width="230" alt="Oppsett" title="Oppsett"></a> <a href="screenshots/i-slett-dugnad-knapp.jpg"><img src="screenshots/i-slett-dugnad-knapp.jpg" width="230" alt="Slett dugnaden (Oppsett, nederst)" title="Slett dugnaden (Oppsett, nederst)"></a> <a href="screenshots/i-slett-dugnad.jpg"><img src="screenshots/i-slett-dugnad.jpg" width="230" alt="Slette dugnaden? (skriv navnet)" title="Slette dugnaden? (skriv navnet)"></a> <a href="screenshots/i-fjern-forelder.jpg"><img src="screenshots/i-fjern-forelder.jpg" width="230" alt="Fjerne forelder? (skriv navnet)" title="Fjerne forelder? (skriv navnet)"></a> <a href="screenshots/i-oppsett-hva-som-vises.jpg"><img src="screenshots/i-oppsett-hva-som-vises.jpg" width="230" alt="Hva som vises" title="Hva som vises"></a> <a href="screenshots/i-avslutning.jpg"><img src="screenshots/i-avslutning.jpg" width="230" alt="Etter avslutning" title="Etter avslutning"></a> <a href="screenshots/i-alle-pakkelister.jpg"><img src="screenshots/i-alle-pakkelister.jpg" width="230" alt="Pakkeliste per forelder" title="Pakkeliste per forelder"></a> <a href="screenshots/i-legg-til-barn.jpg"><img src="screenshots/i-legg-til-barn.jpg" width="230" alt="Legg til barn uten innlogging" title="Legg til barn uten innlogging"></a> <a href="screenshots/i-uten-innlogging.jpg"><img src="screenshots/i-uten-innlogging.jpg" width="230" alt="Barn uten innlogging (åpnet)" title="Barn uten innlogging (åpnet)"></a> <a href="screenshots/i-beskjed-oppgjor.jpg"><img src="screenshots/i-beskjed-oppgjor.jpg" width="230" alt="Beskjed om oppgjør (Oppsett)" title="Beskjed om oppgjør (Oppsett)"></a></p>

<sub>Oversikt · Foreldre per barn (åpnet) · Bestillinger · Varer · Endre vare med bilder · Oppsett · Slett dugnaden (Oppsett, nederst) · Slette dugnaden? (skriv navnet) · Fjerne forelder? (skriv navnet) · Hva som vises · Etter avslutning · Pakkeliste per forelder</sub>

| # | Where | Text |
|---|---|---|
| I1 | Tabs | Oversikt · Foreldre · Bestillinger · Varer · Oppsett |
| I2b | Oversikt, no target | **450 kr** til laget (no bar) · Sett et mål under Oppsett for å vise fremdrift → |
| I2 | Oversikt rows | Salg totalt · Betalt fra foreldre (0 kr av 1 970 kr) · Barn som har solgt (3; foreldre til samme barn telles som ett barn, som under Foreldre → Barn) · Foreldre · Bestillinger · Frist |
| I3 | Sign-up box | Påmeldingslenke for foreldre · Kopier lenke · Bli med som selger selv → / Du er med som selger: mine bestillinger → · Del denne i foreldregruppa. Alle med lenken kan melde seg på som selger |
| I4 | Supplier box | Til leverandøren · *14 stk* · Ingen bestillinger ennå |
| I5 | Status box | Status · Lås når varene er bestilt fra leverandøren · Lås bestillingene |
| I6 | Status, locked | Låst 7. november 2026. Foreldre kan ikke legge til eller endre bestillinger · Lås opp · Avslutt dugnaden |
| I7 | Status, finished | Avsluttet 7. november 2026 · Åpne igjen |
| I26 | After closing | Avslutningsmelding på e-post · Foreldrene får meldingen din, hvor mye dugnaden samlet inn til laget, og hvor mye som kom via dem · Send til 2 foreldre / Send til foreldre som ikke har fått den · Sendt til 2 foreldre · Skriv en avslutningsmelding under Oppsett først · Vennenes personopplysninger · Slett fornavn, e-postadresser og notater fra vennene når varene er levert og alt er betalt, slik personvernteksten lover · Slett vennenes personopplysninger · Slettet 7. november 2026. Beløp og betalinger er beholdt |
| I27 | Confirms after closing | Sende avslutningsmeldingen på e-post til 2 foreldre? · Slette vennenes personopplysninger? Fornavn blir «Venn», og e-postadresser og notater slettes. Beløp og betalinger beholdes. Dette kan ikke angres |
| I8 | Confirms | Låse bestillingene? Foreldre og venner kan ikke bestille eller endre etterpå · Låse opp bestillingene igjen? · Avslutte dugnaden? Avslutningsmeldingen vises da på alle sider · Åpne dugnaden igjen? |
| I9 | Foreldre tab | Pakkeliste for alle foreldre → · two separate choices: Vis: Barn / Foreldre and Sorter: A–Å / Mest til laget (default Barn, A–Å; with Mest til laget the children are ordered by the family's total, Barn ikke oppgitt still last) · Barn: one card per child (*Emma*, the family's totals) with the parent(s) under it, tap a parent for I10; Barn ikke oppgitt (parents who gave no child's name, last) · Emma · 6 bestillinger · **765 kr** til laget · Ola Hansen D-1 · Emma · 4 bestillinger · 0 kr / 1 370 kr · Oppgjort / Skylder 1 370 kr / Betalt 200 kr for mye |
| I28 | Packing list for admins (per forelder) | Pakkeliste · 1 av 2 poser pakket / Alt er pakket (2 poser) · Igjen å pakke (12 stk) · Barn / Foreldre (Barn first: *Emma* · *Ola Hansen*, sorted by child, siblings next to each other; Foreldre: *Ola Hansen* · *Emma*) · Én pose per forelder. Trykk når posen er pakket. Se fordelingen per venn under hver forelder · Lise Berg · Jonas · 5 × Kaffe · 5 stk · Sendt · Fordeling per venn (1) → · Ingen bestillinger ennå |
| I31 | Child's name for admins | Endre navn (on a child's card) · Barn: *Emma H.* (forelderen skrev «*Emma*») · Endre (in a parent's details) · Navn i oversikten / Navn i oversikten (for alle 2 foreldrene) · Bare admin ser dette, for eksempel «Emil H.» når flere barn heter det samme. Foreldre og venner ser fortsatt «*Emma*» · Lagre · Avbryt |
| I32 | Add a child without login (Foreldre tab) | + Legg til barn · For foreldre som ikke vil logge inn. Du legger inn bestillingene og betalingene deres selv, og de får ingen e-post · Barnets fornavn · Forelderens navn (valgfritt) · Mobilnummer (valgfritt) · Legg til / Lagre · Avbryt · badge Uten innlogging · in details: Barn: *Sara* · *Per Olsen* · *+47 933 33 333* Endre · Uten innlogging: du legger inn bestillinger og betalinger, og forelderen får ingen e-post · + Ny bestilling · Se bestillingene → · new orders start as Egen · no «Forelderen får e-post» when marking goods sent |
| I10 | Opened parent | Betalinger · Ingen registrert · Beløp (kr) · Dato · Registrer betaling fra Ola · Slett · Merk varer sendt / Varer sendt 7. november 2026 (angre) · Pakkeliste · Se forelderens side → · Fjern fra dugnaden |
| I11 | Confirms | Slette denne betalingen? · Merke at varene er sendt til Ola Hansen? Forelderen får e-post |
| I30 | Remove a parent (confirm) | Fjerne *Ola Hansen* fra dugnaden? · Dette slettes for godt: *4 bestillinger (565 kr til laget)* og *1 betaling (200 kr)* / Forelderen har ingen bestillinger eller betalinger. Bestillingslenken slutter å virke. Brukeren beholdes, så forelderen kan melde seg på igjen · Skriv «*Ola Hansen*» for å bekrefte (only when there are orders or payments) · Avbryt · Fjern |
| I12 | Empty | Ingen foreldre har meldt seg på ennå. Del påmeldingslenken fra Oversikt |
| I13 | Bestillinger tab | Alle foreldre · Alle typer · Alle / Ubetalt / Betalt / Levert · 5 bestillinger, 1 970 kr · D-1 · K7 · Kari · via Ola Hansen · 7. nov., 10:17 |
| I14 | Varer tab | 120 kr, 50 kr til laget · Skjult · Endre · Kopier / Kopierer … · + Ny vare · A copy is called *Kaffe, filtermalt 500 g* (kopi), starts hidden and opens for editing |
| I15 | Product form | Navn · Kort beskrivelse (with the buttons Fet · Kursiv · • Punktliste; what you see is what friends see) · Pris (kr) · Til laget per stk (kr) · Antall på lager (valgfritt) (hint: Tomt = ingen grense. Solgt så langt: 37 / Totalt tilgjengelig, også de som er solgt. Solgt så langt: 37, igjen: 63) · Rekkefølge · Vises · then the pictures (I16) · Lagre · Avbryt · Slett at the bottom |
| I16 | Pictures | Bilder · Første bilde er hovedbildet. Bruk egne bilder eller bilder leverandøren lar oss bruke · Hoved · Gjør til hoved · Slett · + Legg til bilde · Laster opp … · Lagre varen først, så kan du legge til bilder |
| I17 | Product errors | Beløpet til laget kan ikke være høyere enn prisen · Skriv antallet på lager som et helt tall · Det er allerede solgt 37, så lageret kan ikke være lavere · Slette *Kaffe*? Går ikke hvis noen har bestilt den; skjul den i stedet · Kan ikke slette en vare som er bestilt. Fjern haken for «Vises» i stedet · Slette bildet? |
| I18 | Oppsett: sections | Om dugnaden · Betaling fra foreldre · Tekster foreldrene deler · Avslutning |
| I19 | Oppsett: fields | Navn på dugnaden · Laget (For eksempel Ready G2018. Brukes som {lag} i tekstene) · Hvem som organiserer (Vises på alle sider. Skriv at det er foreldre/supportere, ikke klubben) · Hva pengene går til · Mål (kr til laget) · Bestillingsfrist · Maks antall per vare i én bestilling |
| I20 | Oppsett: payment | Foreldrene vippser det de skylder hit, med betalingskoden sin som melding · Vipps-navn · Vipps-nummer · Beskjed om oppgjør (Vises for hver forelder over beløpet de skal vippse, for eksempel når og hvor varene deles ut og når de skal betale. Tomt felt: ingen beskjed) · Kontaktperson for e-post (Svar på e-poster fra appen går til denne personen) |
| I21 | Oppsett: texts | Du kan bruke {barn}, {lag}, {produkter}, {frist}, {lenke}, {forelder}, {beløp}, {kode}, {vipps}. Foreldrene kan endre teksten før de deler · Kort tekst (SMS, chat) · Lang tekst (Facebook) · Påminnelse om frist (Vises for foreldrene de siste tre dagene før fristen) · Betalingspåminnelse (Per ubetalt bestilling. «Hei!» blir til «Hei Kari!») |
| I25 | Oppsett: Hva som vises | Fremdrift (Linjen med penger til laget og målet, for eksempel «815 kr til laget · Mål: 30 000 kr») · Bidrag per vare (For eksempel «50 kr av hver pose på 120 kr går til laget». Med «Alle» vises det også når lenken deles) · Ansvarlige og kontakt (Navn, rolle og telefon (hvis den enkelte har valgt det) for de ansvarlige. Med «Alle» svarer venner på e-post til kontaktpersonen, ellers til forelderen) · Ikke vist / Foreldre og admin / Alle, også venner · Som admin ser du alltid alt under Oversikt |
| I22 | Oppsett: closing | Avslutningsmelding (Vises på alle sider når dugnaden er avsluttet: hvor mye som ble samlet inn og hva det betaler) |
| I23 | Oppsett: button | Opprett dugnaden / Lagre / Lagret ✓ |
| I29 | Oppsett: delete (bottom, existing campaigns only) | Slett dugnaden · Sletter dugnaden med varer, bilder, bestillinger og betalinger for godt. Vil du bare stoppe bestillingene, bruk «Avslutt dugnaden» under Oversikt · Slett dugnaden / Sletter … · Confirm: Slette *Kaffesalg høsten 2026*? · Varer, bilder, foreldrenes lenker, bestillinger og betalinger slettes for godt. Vennenes lenker slutter å virke. Foreldrenes brukere beholdes. Dette kan ikke angres · Skriv «*Kaffesalg høsten 2026*» for å bekrefte · Avbryt · Slett |
| I24 | New campaign: defaults | Kaffesalg · Foreldre og supportere av … · Alt overskudd går til cupavgifter og reiser for laget |

## J. Default share texts (new campaigns; admins can change them under Oppsett)

<p><a href="screenshots/j-delingstekst-kort.jpg"><img src="screenshots/j-delingstekst-kort.jpg" width="230" alt="Kort tekst (SMS)" title="Kort tekst (SMS)"></a> <a href="screenshots/j-delingstekst-lang.jpg"><img src="screenshots/j-delingstekst-lang.jpg" width="230" alt="Lang tekst (Facebook)" title="Lang tekst (Facebook)"></a></p>

<sub>Kort tekst (SMS) · Lang tekst (Facebook)</sub>

| # | Where | Text |
|---|---|---|
| J1 | Short (SMS) | Dugnaden du faktisk trenger! {barn} og resten av {lag} selger {produkter} til lagkassen. Bestill innen {frist} her: {lenke} Tusen takk for støtten! |
| J2 | Long (Facebook) | Hei alle sammen! / Dugnaden du faktisk trenger! {barn} og resten av {lag} har dugnad til lagkassen. / Vi selger: {produkter} / Bestill innen {frist} her: {lenke} / Du betaler med Vipps til meg ({forelder}, {vipps}) når du har bestilt, og jeg leverer varene når de kommer. / Tusen takk for at du støtter {barn} og laget! |
| J3 | Deadline reminder | Hei! Bare en påminnelse: fristen for å bestille fra {lag} sin dugnad er {frist}. Bestill her: {lenke} Takk! |
| J4 | Payment reminder | Hei! Bestillingen din {kode} er {beløp}. Vipps til {vipps} med melding {kode}. Takk! |

## K. Emails

<p><a href="screenshots/k-epost-innlogging.jpg"><img src="screenshots/k-epost-innlogging.jpg" width="230" alt="K1 Innlogging" title="K1 Innlogging"></a> <a href="screenshots/k-epost-friend-order.jpg"><img src="screenshots/k-epost-friend-order.jpg" width="230" alt="K2 Bestilling" title="K2 Bestilling"></a> <a href="screenshots/k-epost-friend-paid.jpg"><img src="screenshots/k-epost-friend-paid.jpg" width="230" alt="K3 Kvittering" title="K3 Kvittering"></a> <a href="screenshots/k-epost-parent-payment.jpg"><img src="screenshots/k-epost-parent-payment.jpg" width="230" alt="K4 Betaling registrert" title="K4 Betaling registrert"></a> <a href="screenshots/k-epost-goods-sent.jpg"><img src="screenshots/k-epost-goods-sent.jpg" width="230" alt="K5 Varer sendt" title="K5 Varer sendt"></a> <a href="screenshots/k-epost-digest.jpg"><img src="screenshots/k-epost-digest.jpg" width="230" alt="K6 Daglig oppsummering" title="K6 Daglig oppsummering"></a> <a href="screenshots/k-epost-closing.jpg"><img src="screenshots/k-epost-closing.jpg" width="230" alt="K9 Avslutning" title="K9 Avslutning"></a> <a href="screenshots/k-epost-admin-invite.jpg"><img src="screenshots/k-epost-admin-invite.jpg" width="230" alt="K10 Admin-invitasjon" title="K10 Admin-invitasjon"></a></p>

<sub>K1 Innlogging · K2 Bestilling · K3 Betalt · K4 Betaling registrert · K5 Varer sendt · K6 Daglig oppsummering · K9 Avslutning · K10 Admin-invitasjon</sub>

| # | Email | Subject / text |
|---|---|---|
| K1 | Login (Supabase template) | **Innloggingskode for dugnaden** · Logg inn på dugnaden · Skriv inn denne koden på siden du har åpen: · *the code, no link (email security filters open links and that used the code up)* · Koden virker i én time. Har du ikke bedt om denne e-posten, kan du se bort fra den |
| K2 | Friend ordered (opt-in) | **Bestilling K7: Vipps 240 kr til Ola Hansen** · Takk for bestillingen, Kari! · Totalt · Vipps **240 kr** til **Ola Hansen, +47 912 34 568**, melding **K7** · Se status på bestillingen · Ola Hansen leverer varene når de kommer (when A22 was ticked: + . Når Ola har registrert betalingen, får du kvitteringen som PDF på e-post) |
| K3 | Friend paid, only when A22 was ticked = receipt | **Kvittering for bestilling K7** · the receipt as C10 · Kvitteringen ligger ved som PDF · Se kvitteringen på nett (opens `/kvittering/…`) · `kvittering-K7.pdf` attached |
| K4 | Parent payment registered | **Betaling registrert: 1 440 kr av 1 440 kr** · Takk, Ola! · Vi har registrert betalingen din for *Kaffesalg*. Du har nå betalt **1 440 kr** av **1 440 kr** · Det gjenstår … / Du har betalt … for mye. Vi tar kontakt / Alt er betalt. Tusen takk! · Se dine bestillinger |
| K5 | Goods sent | **Varene til *Kaffesalg* er på vei til deg** · Varene er på vei, Ola! · Varene for bestillingene dine er sendt til deg. Åpne pakkelisten på mobilen og kryss av hver bestilling når den er pakket. Merk «levert» når vennen har fått varene · Åpne pakkelisten · Til bestillingene dine |
| K6 | Daily digest (20:00) | **3 nye bestillinger siden sist (720 kr)** / **1 ny bestilling siden sist (240 kr)** · Nye bestillinger, Ola · Nye totalt · Totalt bestilt via deg: … · Ikke betalt ennå: 480 kr fra Kari, Per / Alle venner har betalt · Åpne bestillingene · Du får denne e-posten bare på dager med nye bestillinger via lenken din |
| K9 | Closing message (button on Oversikt) | **Kaffesalg: takk for innsatsen!** · Takk for innsatsen, Ola! · *the closing message* · Til laget totalt · 1 015 kr · Via deg: 765 kr · Se dine bestillinger |
| K10 | Admin invitation (Innstillinger → Legg til) | **Du er lagt til som administrator i ProDugnad** · Du er lagt til som administrator · Du kan nå sette opp dugnader, varer og foreldre, og registrere betalinger i ProDugnad · Logg inn med denne e-postadressen. Du får en kode på e-post, ikke noe passord · Logg inn · Fyll gjerne inn navn, rolle og telefon under Innstillinger når du er logget inn |
| K7 | Footer of K2–K6 | *Kaffesalg* er organisert av *Foreldre og supportere av Ready G2018*, ikke av klubben direkte / *Alt overskudd går til …* / To parents: Kontakt: *Kari Nordmann* (svar på denne e-posten). To friends: Spørsmål? Svar på denne e-posten, så kommer den til Ola |
| K8 | Sender name | *Foreldre og supportere av Ready G2018* via ProDugnad |

## L. Link previews (Messenger, WhatsApp, SMS)

<p><a href="screenshots/l-forhandsvisning-bestilling.jpg"><img src="screenshots/l-forhandsvisning-bestilling.jpg" width="230" alt="L1 Bestillingslenke" title="L1 Bestillingslenke"></a> <a href="screenshots/l-forhandsvisning-pamelding.jpg"><img src="screenshots/l-forhandsvisning-pamelding.jpg" width="230" alt="L2 Påmeldingslenke" title="L2 Påmeldingslenke"></a> <a href="screenshots/l-forhandsvisning-standard.jpg"><img src="screenshots/l-forhandsvisning-standard.jpg" width="230" alt="L3 Alt annet" title="L3 Alt annet"></a></p>

<sub>L1 Bestillingslenke · L2 Påmeldingslenke · L3 Alt annet</sub>

| # | Link | Title / text |
|---|---|---|
| L1 | Order link | **Kaffesalg – bestill via Ola Hansen** · Foreldre og supportere av Ready G2018. Bestill via Ola Hansen, forelder til Emma. *Alt overskudd …* 50 kr av hver Kaffe, filtermalt 500 g går til laget |
| L2 | Sign-up link | **Bli med som selger: Kaffesalg** · Foreldre og supportere av Ready G2018. Meld deg på, så får du din egen bestillingslenke å dele. *Alt overskudd …* |
| L3 | Everything else | **ProDugnad** · Bestill og støtt laget. Enkelt, uten innlogging, og du betaler med Vipps |
| L4 | Default picture | PRODUGNAD · Bestill og støtt laget. Enkelt, uten innlogging, og du betaler med Vipps |

## M. Error messages

<p><a href="screenshots/m-feil-uten-navn.jpg"><img src="screenshots/m-feil-uten-navn.jpg" width="230" alt="Bestill uten navn" title="Bestill uten navn"></a> <a href="screenshots/m-feil-lenke.jpg"><img src="screenshots/m-feil-lenke.jpg" width="230" alt="Feil lenke" title="Feil lenke"></a> <a href="screenshots/m-side-finnes-ikke.jpg"><img src="screenshots/m-side-finnes-ikke.jpg" width="230" alt="Side finnes ikke" title="Side finnes ikke"></a></p>

<sub>Bestill uten navn · Feil lenke · Side finnes ikke</sub>

| # | When | Text |
|---|---|---|
| M1 | Ordering after close | Dugnaden tar ikke imot flere bestillinger |
| M2 | Changing after lock | Bestillingene er låst fordi varene er bestilt fra leverandøren |
| M3 | Missing name | Skriv inn et fornavn |
| M4 | Bad email | E-postadressen ser ikke riktig ut |
| M5 | Too many | Antallet er for høyt |
| M6 | Product removed | En av varene finnes ikke lenger. Last siden på nytt |
| M7 | Other product problem | Noe gikk galt med varene. Last siden på nytt |
| M8 | Too many orders at once | Mange bestillinger akkurat nå. Prøv igjen om litt |
| M9 | Sign-up form | Fyll inn navn og telefonnummer |
| M10 | Not logged in | Du må logge inn først |
| M11 | No access | Du har ikke tilgang til dette |
| M12 | Add admin, unknown | Fant ingen bruker med den e-postadressen. Personen må logge inn én gang først |
| M13 | Remove last admin | Det må være minst én admin |
| M14 | Extra stock | Dette er ikke en ekstrabestilling · Du har ikke så mange igjen av ekstrabestillingen |
| M15 | No connection | Fikk ikke kontakt med serveren. Sjekk nettet og prøv igjen |
| M16 | Anything else | Noe gikk galt. Prøv igjen |
| M17 | Crash | Noe gikk galt · Siden kunne ikke vises. Prøv å laste inn på nytt. Hjelper ikke det, ta kontakt med de ansvarlige · Last inn på nytt |
| M18 | After an update | Ny versjon · Appen er oppdatert. Last inn siden på nytt for å fortsette |
| M19 | Unknown page | Fant ikke siden |
| M20 | Confirm dialog (the app's own, never the browser's) | *the question* · Avbryt · *Slett / Lås / Lås opp / Avslutt / Åpne igjen / Send / Merk sendt / Gjør til admin / Fjern admin / Fjern* · For things that can't be undone: Skriv «*navn*» for å bekrefte (the red button stays grey until the name is typed; capitals don't matter) |
| M21 | Delete dugnad, wrong name | Navnet stemmer ikke med dugnadens navn |
| M22 | The app can't start (too old a browser, an error before the first page; plain HTML in `index.html`) | Siden kunne ikke åpnes · Nettleseren din er trolig for gammel. Oppdater Samsung Internet eller Chrome (Play Butikk eller Galaxy Store) og trykk på lenken igjen · Åpnet du lenken inne i en annen app, velg «Åpne i nettleser» eller kopier lenken til Chrome · Last inn på nytt · Nettleser: *name and version* |
| M23 | JavaScript turned off | ProDugnad trenger JavaScript. Slå det på i nettleseren og last inn siden på nytt |
