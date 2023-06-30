# Trigger Automations

Spotler heeft de [module Automations](https://helpcenter.spotler.nl/hc/nl/articles/4403836193938-Introductie-Automatiseringen) en de oudere [module Campagne](https://helpcenter.spotler.nl/hc/nl/articles/360034938254-Introductie-starten-met-campagnes). Met deze modules is het mogelijk om volledig geautomatiseerde e-mails te verzenden op basis van bepaalde veranderingen. Op deze manier kun je volledige klanttrajecten creëren.

Met SpotlerAutomate kun je deze Automatiseringen (en Campagnes) ook starten vanuit Dynamics 365. Denk bijvoorbeeld aan een welkomstproces voor nieuwe klanten, een e-mail met een brochure of een automatische _'klantlevenscycluscampagne'_ die relevant is voor de ontvanger.

* **[Automations](#automations)**
* **[Campagnes](#campagnes)**

---

## Automations

Een Automatisering moet worden aangemaakt in Spotler. Voeg een Externe Trigger toe en geef deze een goede naam (deze naam is zichtbaar in Dynamics 365). Hierdoor wordt automatisch een code gegenereerd.

![image](https://user-images.githubusercontent.com/8554104/211743745-ef325dca-332a-4b97-9ec9-42227ef4cf8b.png)

❗Vergeet niet om de status van de Automatisering te wijzigen naar _Definitief_ en [publiceer deze](https://helpcenter.spotler.nl/hc/nl/articles/4407729601042-Publisher).

💡Tip: Tweemaal per dag worden Automatiseringen gesynchroniseerd met Dynamics 365. Je kunt dit ook zelf vernieuwen door een _[Spotler Job](https://github.com/AutomateValue/Support/wiki/Spotler-Jobs-nl-NL)_ aan te maken met de bewerking **Automatiseringen vernieuwen**.

### Start Automation

Om een Automatisering te starten vanuit Dynamics 365, maken we een _[Spotler Job](https://github.com/AutomateValue/Support/wiki/Spotler-Jobs-nl-NL)_ aan met de bewerking **Start Automatisering**.

Selecteer de Klant (=Account/Contact) of een Lead waarvoor je de Automatisering wilt starten.

Selecteer de gewenste Automatisering die je wilt activeren. Houd er rekening mee dat de lijst zowel Automatiseringen (🚀) als [Campagnes](https://github.com/AutomateValue/Support/wiki/Trigger-Automations-nl-NL#campagnes) (📢) bevat!

Druk nu op **Opslaan** om de _Spotler Job_ aan te maken. Hierdoor wordt de Automatisering gestart.

![image](https://user-images.githubusercontent.com/8554104/211819293-873643f6-9195-4077-aaa8-f6c1cbde1e4a.png)

In Spotler, onder _Automatisering > Publisher_, kun je het aantal keren zien dat de gepubliceerde Automatisering is geactiveerd. Vanuit hier is het ook mogelijk om het [Rapport](https://helpcenter.spotler.nl/hc/nl/articles/5498046682514-Rapportage-automation) in te zien.

![image](https://user-images.githubusercontent.com/8554104/211821875-69e70955-7889-4abc-b5de-c3ac16d1287f.png)

Wanneer een Automatisering wordt geactiveerd, zal de _Spotler Job_ worden bijgewerkt met het resultaat. Indien succesvol dan is _Result Code_ `OK` en heeft _AutomationContactId_ een waarde. Deze waarde is de id voor een specifieke run die gestart is, in die optional gebruikt kan worden om deze run van de Automation te stoppen.

![job-result](https://user-images.githubusercontent.com/8554104/211825559-90ecc5f6-23f5-4fdb-8046-c1d233300a66.png)

Succesvolle Automatiseringen worden als berichten getoond in de tijdlijn van de Klant/Lead/Account.

![timeline-post](https://user-images.githubusercontent.com/8554104/212201208-38f7a7c3-9be5-4603-9581-ad38335f91a2.png)

#### Automatiseringsvelden

Het is mogelijk om berichten die worden verzonden via Automatiseringen te personaliseren met gegevens uit Dynamics 365. Deze gegevens kunnen worden toegevoegd wanneer we een automatisering triggeren, en hoeven daarom niet vooraf bekend te zijn bij Spotler.

Om te definiëren welke gegevens kunnen worden toegevoegd aan een trigger, voegen we [Automatiseringsvelden toe aan berichten](https://helpcenter.spotler.nl/hc/nl/articles/360012079993-Trigger-automatiseringen#h_01FZTD9JVRE58KPHRG5TJ9AK67), zoals `[automatiseringsveld:factuurEmail]`. Wanneer we dit doen, wordt het automatiseringsveld `factuurEmail` beschikbaar om aan de trigger toe te voegen.

Wanneer we een **Spotler Job** aanmaken in Dynamics 365 en de bewerking **Start Automation** selecteren, worden de Automatiseringsvelden automatisch vooraf ingevuld met alle mogelijke velden en het verwachte gegevenstype (`STRING`, `URL` of `PRODUCTLIST`). De velden worden gescheiden door puntkomma's en/of Enters.

![image](https://user-images.githubusercontent.com/8554104/211813194-a5e16af5-3328-4d84-a828-fb827ec827d5.png)

We moeten de typehint vervangen door de werkelijke gegevens die we aan de Automatisering willen doorgeven. Laat het leeg of verwijder het _Automatiseringsveld_ als je geen waarde wilt doorgeven. De volgende voorbeelden zijn allemaal geldig:

```text
invoiceEmail=invoice@company.com;invoiceCode=;invoiceVatNumber=NL123456
```

```text
invoiceEmail=invoice@company.com;invoiceVatNumber=NL123456
```

```text
invoiceEmail=invoice@company.com;
invoiceCode=;
invoiceVatNumber=NL123456
```

```text
invoiceEmail=invoice@company.com
invoiceCode=
invoiceVatNumber=NL123456
```

```text
invoiceEmail=invoice@company.com
invoiceVatNumber=NL123456
```

Wanneer de typehint `PRODUCTLIST` is, dan kunnen we meer dan één waarde toevoegen aan de Automatiseringsveld. Ze moeten tussen 
accolades geplaats worden, opgedeeld door komma's (bijv. `{<STRING>,<STRING>,<STRING>,etc}`).

Dus:

```text
crosssell={<PRODUCTLIST>}
```

Wordt:

```text
crosssell={123,567,891}
```

### Stop Automation

Soms willen we een reeds lopende automatisering stoppen. Bijvoorbeeld wanneer een _'Nieuwe Klantreis'_-automatisering is gestart, maar de klant de aankoop heeft geannuleerd.

We kunnen een automatisering stoppen op dezelfde manier als we een automatisering starten, door het maken van een _[Spotler Job](https://github.com/AutomateValue/Support/wiki/Spotler-Jobs-nl-NL)_.

Maak een _Spotler Job_ aan met de bewerking **Stop Automation**.

Selecteer de Klant of Lead en de Automation die we willen stoppen. Druk op **Opslaan** om de _Spotler Job_ aan te maken. Dit zal de Automation stoppen.

![image](https://user-images.githubusercontent.com/8554104/211825263-5831e971-17a5-43de-ba3a-40f6a734d51d.png)

Dit zal alle lopende automatiseringen stoppen voor deze specifieke automatisering en contact.

#### Stoppen van een specifieke run

Als je alleen een specifieke run wilt stoppen, kun je de _AutomationContactId_ gebruiken. De _AutomationContactId_ wordt opgeslagen in de _Spotler Job_ die de automatisering heeft gestart. Er zijn geen andere parameters nodig, behalve de _AutomationContactId_.

Je kunt meerdere _AutomationContactId_'s specificeren door ze te scheiden met een komma.

![image](https://user-images.githubusercontent.com/8554104/211827793-f4526d83-d1ad-446c-8d02-4aa45318a323.png)

---

## Campagnes

Er moet een campagne worden aangemaakt in Spotler. Voeg een externe trigger toe en geef deze een goede naam (deze naam zal zichtbaar zijn in Dynamics 365). Dit zal automatisch een campagnecode genereren.

![image](https://user-images.githubusercontent.com/8554104/211952677-6c8f1208-ae21-4567-b01f-1721369d24a6.png)

❗Vergeet niet om de status van de campagne te wijzigen naar _Actief_.

💡Tip: Twee keer per dag worden campagnes gesynchroniseerd met Dynamics 365. Je kunt dit ook zelf vernieuwen door een _[Spotler Job](https://github.com/AutomateValue/Support/wiki/Spotler-Jobs-nl-NL)_ te maken met de bewerking **Refresh Automations**.

### Start campagne

Om een campagne vanuit Dynamics 365 te starten, maken we een _[Spotler Job](https://github.com/AutomateValue/Support/wiki/Spotler-Jobs-nl-NL)_ aan met de bewerking **Start Automation**.

Selecteer de klant (= Account/Contactpersoon) of een lead waarvoor je de automatisering wilt starten.

Selecteer de gewenste campagne die je wilt triggeren. Houd er rekening mee dat de lijst zowel [Automatiseringen](https://github.com/AutomateValue/Support/wiki/Trigger-Automations-nl-NL#automations) (🚀) als campagnes (📢) bevat!

Druk nu op **Opslaan** om de _Spotler Job_ aan te maken. Dit zal de campagne starten.

![image](https://user-images.githubusercontent.com/8554104/211819293-873643f6-9195-4077-aaa8-f6c1cbde1e4a.png)

In Spotler, onder _Campagnes > Overzicht_, kun je het aantal keren zien dat de campagne is getriggerd.

![image](https://user-images.githubusercontent.com/8554104/211957396-6b9c1479-e2e5-468c-9250-efe1f30399d2.png)

### Stop campagne

Soms willen we een al lopende campagne stoppen. Bijvoorbeeld wanneer een _'Nieuwe klantreis'-campagne_ is gestart, maar de klant de aankoop heeft geannuleerd.

We kunnen de campagne op dezelfde manier stoppen als we hem hebben gestart, door een _[Spotler Job](https://github.com/AutomateValue/Support/wiki/Spotler-Jobs-nl-NL)_ aan te maken.

Maak een _Spotler Job_ aan met de bewerking **Stop Automation**.

Selecteer de klant of lead en de campagne die je wilt stoppen. Druk op **Opslaan** om de _Spotler Job_ aan te maken. Dit zal de campagne stoppen.
