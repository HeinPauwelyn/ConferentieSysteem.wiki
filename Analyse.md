## Database model

[![][1]][1]

## Klassenmodel

[![][2]][2]

## Navigatie model

### Web applicatie

[![][3]][3]

### Windows applicatie

[![][4]][4]

## Use case model

[![][5]][5]

## Senario's

### Conferentie plannen

**Doel:** Het aanmaken en plannen van conferenties.

**Succes:** De conferentie is volledig in orde

**Actor:** Conferentie voorzitter

**Precondietes:** Conferentie moet SMART zijn (Specifiek, meetbaar, acepteerbaar, realistisch en tijdsgebonden)

**Trigger:** Voorzitter wilt een conferentie geven

**Senario:**

1. Legt onderwerp vast van de conferentie
2. Legt lokaal vast
3. Neemt contact op met extern bedrijf voor uiteindelijk experten uit te nodigen om te valideren als ze interesse hebben.
   - Bedrijf heeft geen interesse
      1. Herhaal stap 3 maar met een ander bedrijf.    
4. Selecteer experten op basis van het onderwerp van de conferentie, de criteria die hij wenst en eventueel de ingevulde evaluaties.
5. Nodigen de experten uit
   - Expert heeft geen interesse of kan niet
      1. Herhaal stap 5 maar met een andere expert
6. Maakt contract op met expert
7. Maakt een uurregeling.
8. Plaats de conferentie online en zorgt voor een inschrijvingsmanier.

### Inschrijven via internet

**Doel:** Deelnemers kunnen zich inschrijven voor de conferentie zodat ze gekend zijn in het systeem en kunnen deelnemen aan de conferentie.

**Succes:** De deelnemer kan deelnemen aan de conferentie

**Actor:** Deelnemer

**Precondites:** De conferentie mag niet volzet zijn

**Trigger:** Deelnemer wilt bijleren over dat onderwerp

**Senario:**

1. Deelnemer selecteert de conferentie waarvoor hij zich wilt inschrijven
2. Gaat naar inschrijvingsformulier en vult alle gegevens in.
   - Niet alles is ingevuld
      1. Pagina heeft een foutmelding dat bepaalde velden niet zijn ingevuld
      2. Gaat verder met stap 2.
   - Gebruiker is niet aangemeld
      1. Meld zich aan met gebruikersnaam en wachtwoord
         - Wachtwoord is niet correct
            1. Geeft een foutmelding dat wachtwoord of gebruikersnaam verkeerd is.
         - Gebruiker is het wachtwoord vergeten
            1. krijgt een e-mail met een nieuw daarin een code.
            2. Deze code vult hij in het systeem.
            3. Gebruiker typt twee keer zijn wachtwoord in om typ fouten te voorkomen.
               - De wachtwoorden komen niet overeen
                  1. Het systeem geeft een foutmelding
                  2. Gaat verder met stap 2
            4. Gaat verder met stap 2
      2. Gaat naar stap 2.
   - Gebruiker heeft geen account
      1. Registratie in het systeem met gebruikersnaam en wachtwoord
      2. Ontvangt een bevestiging e-mail
      3. Meld zich aan en gaat verder mat stap 2.
3. Systeem ontvangt de inschrijving
4. Ontvangt een bevestiging e-mail met uurregeling en gegevens van persoon ter controle.
   - Hij ontdekt een fout
      1. Stuurt een e-mail naar het bedrijf met precieze omschrijving van de fout
      2. Ontvanger veranderd de wijziging in het systeem.

### Registratie evaluaties

**Doel:** De registraties worden ingevuld zodat de voorzitters kunnen weten hoe de experten het gedaan hebben.

**Succes:** De uitslag is goed berekend.

**Actor:** Administratieve medewerker

**Precondites:** De evaluatie moeten volledig in orde zijn.

**Trigger:** De evaluaties zijn ingevuld

**Senario:**

1. Verzamelt alle evaluaties
2. Plaatst de antwoorden van de deelnemers in het systeem
   - event of beschrijving van afwijkingen
      1. Antwoord is niet of verkeerd ingevuld
      2. Vult de evaluatie niet in het systeem.
      3. Gaat verder mat stap 2
3. Systeem berekend de uitslag en toont die en slaat op.


[1]: https://github.com/HeinPauwelyn/ConferentieSysteem/blob/master/Analyse/Database%20model.png?raw=true
[2]: https://github.com/HeinPauwelyn/ConferentieSysteem/blob/master/Analyse/Klassenmodel.png?raw=true
[3]: https://github.com/HeinPauwelyn/ConferentieSysteem/blob/master/Analyse/navigatie%20model%20web.png?raw=true
[4]: https://github.com/HeinPauwelyn/ConferentieSysteem/blob/master/Analyse/navigatie%20model%20win.png?raw=true
[5]: https://github.com/HeinPauwelyn/ConferentieSysteem/blob/master/Analyse/use%20cace%20model.png?raw=true