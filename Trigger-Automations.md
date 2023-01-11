# Introduction

Spotler has the [Automations module](https://helpcenter.spotler.nl/hc/en-us/articles/4403836193938-Introduction-Automations) and the older [Campaign module](https://helpcenter.spotler.nl/hc/en-us/articles/360034938254-Introduction-getting-started-with-campaigns). With these modules it is possible to send 1-on-1 mails based on certain changes, fully automated.

With SpotlerAutomate you can also trigger these Automations (and Campaigns) from within Dynamics 365. Consider, for example, a welcome process for new customers, an e-mail with a brochure or an automatic 'customer lifecycle campaign' that is relevant to the recipient.

# Automations

An Automation needs to be created in Spotler. Add an External Trigger and give it a good label (this label will be visible in Dynamics 365). This will automatically generate a Code.

![image](https://user-images.githubusercontent.com/8554104/211743745-ef325dca-332a-4b97-9ec9-42227ef4cf8b.png)

Don't forget to change the status of the Automaton to _Final_ and [publish it](https://helpcenter.spotler.nl/hc/en-us/articles/4407729601042-Publisher).

Twice a day, Automations will be synchronized to Dynamics 365. You can also refresh this yourself by creating a _Spotler Job_ with the operation **Refresh Automations.**

## Start Automation

To start an Automation from Dynamics 365, we create a _Spotler Job_ with the operation **Start Automation**.

Select the Customer (=Account/Contact) or a Lead for wich you want to start the Automation.

Select the desired Automation you want to trigger. Keep in mind that the list contains both Automations (🚀) and Campaigns (📢)!

Now press **Save** to create the _Spotler Job_ and trigger the Automation.

![image](https://user-images.githubusercontent.com/8554104/211819293-873643f6-9195-4077-aaa8-f6c1cbde1e4a.png)

In Spotler, under Automation > Publisher, you can see then number of the times the published Automation is triggered. From here it is also possible to see the [Report](https://helpcenter.spotler.nl/hc/en-us/articles/5498046682514-Report-Automation).

![image](https://user-images.githubusercontent.com/8554104/211821875-69e70955-7889-4abc-b5de-c3ac16d1287f.png)


### Automation Fields

It is possible to personalize messages that are sent by Automations with data from Dynamics 365. This data can be added when we trigger an automation, and therefore doesn't need to be known to Spotler.

To define which data can be added to a trigger, we add [Automation Fields to message(s)](https://helpcenter.spotler.nl/hc/en-us/articles/360012079993-Trigger-automations#h_01G7AM77R22TZSSNGRWCK6HPMB), like `[automationfield:invoiceEmail]`. When we do this, the automation field `invoiceEmail` will become available to add to the trigger.

When we create a **Spotler Job** in Dynamics 365 and select the operation **Start Automation**, the Automation Fields will be prepopulated with all the possible fields and the expected type of the value (`STRING`, `URL` or `PRODUCTLIST`). The fields are separated with semicolons, but you can also use `Enter`s.

![image](https://user-images.githubusercontent.com/8554104/211813194-a5e16af5-3328-4d84-a828-fb827ec827d5.png)

We need to replace the type hint with the actual data we want to pass to the Automation. Leave it blank or remove the _Automation Field_, if you don't want to pass a value. The following examples are all valid:

```
invoiceEmail=invoice@company.com;invoiceCode=;invoiceVatNumber=NL123456
```

```
invoiceEmail=invoice@company.com;invoiceVatNumber=NL123456
```

```
invoiceEmail=invoice@company.com;
invoiceCode=;
invoiceVatNumber=NL123456
```

```
invoiceEmail=invoice@company.com
invoiceCode=
invoiceVatNumber=NL123456
```

```
invoiceEmail=invoice@company.com
invoiceVatNumber=NL123456
```

When the type hint is a `PRODUCTLIST`, we can add more than one value to the Automation Field. They need to be placed in curly brackets, separated by commas (like `{<STRING>,<STRING>,<STRING>,etc}`).

So:
```
crosssell={<PRODUCTLIST>}
```
Becomes:
```
crosssell={123,567,891}
```

## Stop Automation

# Campaigns

A Campagne needs to be created in Spotler. Add an External Trigger and give it a good name (this name will be visible in Dynamics 365). This will generate automatically a Campagne Code.

![image](https://user-images.githubusercontent.com/8554104/211740729-59a2e8b4-51d5-42d9-8b7b-8ed7d4af5d8f.png)

Don't forget to change the status of the Campagne to _Active_.

Twice a day, Ccampaigns will be synchronized to Dynamics 365. You can also refresh this yourself by creating a _Spotler Job_ with the operation **Refresh Automations.**

## Start Campaign


## Stop Campaign