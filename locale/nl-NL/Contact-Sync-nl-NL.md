# Introductie

Met SpotlerAutomate worden nieuwe en gewijzigde Contacts in Microsoft D365 automatisch ook nieuwe en gewijzigde Contacts in Spotler. Dit geldt zowel voor klanten als voor leads. Als je een Contact verwijdert in Dynamics CRM, worden bij die Contact in Spotler alle permissies uitgezet zodat deze Contact niet meer gemaild wordt.

![image](https://user-images.githubusercontent.com/8554104/211318844-ab115cca-42bb-4034-94f5-d277b2898d0e.png)

Met betrekking tot de contactensynchronisatie de volgende handelingen gesynchroniseerd:

- Toevoegen contactpersoon/ lead/ klant (account)
- Wijzigen contactpersoon/ lead/ klant (account)
- Verwijderen contactpersoon/ lead/ klant (account)
- Deactiveren contactpersoon/ lead/ klant (account)
- Het-activeren contactpersoon/ lead/ klant (account)

## Welke contactgegevens worden standaard gesynchroniseerd?

Welke gegevens worden gesynchroniseerd kan aangepast worden door de mapping van D365 naar Spotler aan te passen. Door contact op te nemen met onze Support kunnen wij deze mapping aanpassen voor u.
Standaard worden de volgende gegevens gesynchroniseerd naar Spotler.

- Contactpersoon
  - Alle NAW-gegevens in het tabblad Summary (behalve de functietitel, fax en contactvoorkeuren)
  - Het geslacht en geboortedatum in het tabblad Details
  - De permissies in het tabblad Marketing
    - Permissies zijn aanmeldingen voor mailingen van de contactpersonen. De afwezigheid van permissies kan gebruikt worden om contactpersonen uit te sluiten bij een mailing.
- Lead
  - Alle NAW-gegevens in het tabblad Summary (behalve de lead topic en functietitel)
  - De bedrijfsnaam in het tabblad Summary
- Klant (account)
  - Alle NAW-gegevens in het tabblad Summary

Synchronisatie worden uitgevoerd nadat een Contactrecord in Dynamics 365

- Is aangemaakt
- Gewijzigde contactgegevens heeft en is opgeslagen
- Een gewijzigde recordstatus heeft (actief/inactief)
- Verwijderd wordt

## Toevoegen contactpersoon/ lead/ klant (account)

Maak in D365 een nieuw contactpersoon aan bij Contacts.

Vul de contactpersoon gegevens in. Verplicht is minimaal de achternaam van de contactpersoon. Sla daarna de contactpersoon op.
