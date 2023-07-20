# Trigger Automations

Spotler has the [Automations module](https://helpcenter.spotler.nl/hc/en-us/articles/4403836193938-Introduction-Automations) and the older [Campaign module](https://helpcenter.spotler.nl/hc/en-us/articles/360034938254-Introduction-getting-started-with-campaigns). With these modules it is possible to send 1-on-1 mails based on certain changes, fully automated. In this way you can create full customer journeys.

With SpotlerAutomate you can also trigger these Automations (and Campaigns) from within Dynamics 365. Consider, for example, a welcome process for new customers, an e-mail with a brochure or an automatic _'customer lifecycle campaign'_ that is relevant to the recipient.

* **[Automations](#automations)**
* **[Campaigns](#campaigns)**

---

## Automations

An Automation needs to be created in Spotler. Add an External Trigger and give it a good label (this label will be visible in Dynamics 365). This will automatically generate a Code.

![image](https://user-images.githubusercontent.com/8554104/211743745-ef325dca-332a-4b97-9ec9-42227ef4cf8b.png)

❗Don't forget to change the status of the Automaton to _Final_ and [publish it](https://helpcenter.spotler.nl/hc/en-us/articles/4407729601042-Publisher).

💡Tip: Twice a day, Automations will be synchronized to Dynamics 365. You can also refresh this yourself by creating a _[Spotler Job](https://github.com/AutomateValue/Support/wiki/Spotler-Jobs)_ with the operation **Refresh Automations**.

### Start Automation

To start an Automation from Dynamics 365, we create a _[Spotler Job](https://github.com/AutomateValue/Support/wiki/Spotler-Jobs)_ with the operation **Start Automation**.

Select the Customer (=Account/Contact) or a Lead for which you want to start the Automation.

Select the desired Automation you want to trigger. Keep in mind that the list contains both Automations (🚀) and [Campaigns](https://github.com/AutomateValue/Support/wiki/Trigger-Automations#campaigns) (📢)!

Now press **Save** to create the _Spotler Job_. This will trigger the Automation to start.

![image](https://user-images.githubusercontent.com/8554104/211819293-873643f6-9195-4077-aaa8-f6c1cbde1e4a.png)

In Spotler, under _Automation > Publisher_, you can see then number of the times the published Automation is triggered. From here it is also possible to see the [Report](https://helpcenter.spotler.nl/hc/en-us/articles/5498046682514-Report-Automation).

![image](https://user-images.githubusercontent.com/8554104/211821875-69e70955-7889-4abc-b5de-c3ac16d1287f.png)

When the Automation has been triggered, the _Spotler Job_ will be updated with the result. When successful the _Result Code_ will be `OK` and _AutomationContactId_ will have a value. This value represents the specific run that is started, which optionally can be used to stop the Automation. 

![job-result](https://user-images.githubusercontent.com/8554104/211825559-90ecc5f6-23f5-4fdb-8046-c1d233300a66.png)

Successful started Automations are also shown as post in the Timeline of the Contact, Lead or Account.

![timeline-post](https://user-images.githubusercontent.com/8554104/212201208-38f7a7c3-9be5-4603-9581-ad38335f91a2.png)

#### Automation Fields

It is possible to personalize messages that are sent by Automations with data from Dynamics 365. This data can be added when we trigger an automation, and therefore doesn't need to be known to Spotler beforehand.

To define which data can be added to a trigger, we add [Automation Fields to message(s)](https://helpcenter.spotler.nl/hc/en-us/articles/360012079993-Trigger-automations#h_01G7AM77R22TZSSNGRWCK6HPMB), like `[automationfield:invoiceEmail]`. When we do this, the automation field `invoiceEmail` will become available to add to the trigger.

When we create a **Spotler Job** in Dynamics 365 and select the operation **Start Automation**, the Automation Fields will be prepopulated with all the possible fields and the expected type of the value (`STRING`, `URL` or `PRODUCTLIST`). The fields are separated with semicolons and/or Enters.

![image](https://user-images.githubusercontent.com/8554104/211813194-a5e16af5-3328-4d84-a828-fb827ec827d5.png)

We need to replace the type hint with the actual data we want to pass to the Automation. Leave it blank or remove the _Automation Field_, if you don't want to pass a value. The following examples are all valid:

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

When the type hint is a `PRODUCTLIST`, we can add more than one value to the Automation Field. They need to be placed in curly brackets, separated by commas (like `{<STRING>,<STRING>,<STRING>,etc}`).

So:

```text
crosssell={<PRODUCTLIST>}
```

Becomes:

```text
crosssell={123,567,891}
```

### Stop Automation

Sometimes we want to stop an already running Automation. For example, when a _'New Customer Journey'_-Automation is started, but the customer canceled the purchase.

We can stop an Automation in the same way we started an Automation, by creating a _[Spotler Job](https://github.com/AutomateValue/Support/wiki/Spotler-Jobs)_.

Create a _Spotler Job_ with the operation **Stop Automation**.

We select the Customer or Lead and the Automation we want to stop. Press **Save** to create the _Spotler Job_. This will trigger the Automation to stop.

![image](https://user-images.githubusercontent.com/8554104/211825263-5831e971-17a5-43de-ba3a-40f6a734d51d.png)

This will stop all the running automation's for this specific Automation and Contact.

#### Stop a specific run

If you only want to stop a specific run, you can use the _AutomationContactId_. The _AutomationContactId_ is stored in the _Spotler Job_ that triggered the Automation to start. No other parameters are needed, except for the _AutomationContactId_.

You can specify multiple _AutomationContactId_'s by separating them with a comma.

![image](https://user-images.githubusercontent.com/8554104/211827793-f4526d83-d1ad-446c-8d02-4aa45318a323.png)

---

## Campaigns

A Campagne needs to be created in Spotler. Add an External Trigger and give it a good name (this name will be visible in Dynamics 365). This will generate automatically a Campagne Code.

![image](https://user-images.githubusercontent.com/8554104/211952677-6c8f1208-ae21-4567-b01f-1721369d24a6.png)

❗Don't forget to change the status of the Campagne to _Active_.

💡Tip: Twice a day, Campaigns will be synchronized to Dynamics 365. You can also refresh this yourself by creating a _[Spotler Job](https://github.com/AutomateValue/Support/wiki/Spotler-Jobs)_ with the operation **Refresh Automations**.

### Start Campaign

To start a Campaign from Dynamics 365, we create a _[Spotler Job](https://github.com/AutomateValue/Support/wiki/Spotler-Jobs)_ with the operation **Start Automation**.

Select the Customer (=Account/Contact) or a Lead for which you want to start the Automation.

Select the desired Campaign you want to trigger. Keep in mind that the list contains both [Automations](https://github.com/AutomateValue/Support/wiki/Trigger-Automations#automations) (🚀) and Campaigns (📢)!

Now press **Save** to create the _Spotler Job_. This will trigger the Campaign to start.

![image](https://user-images.githubusercontent.com/8554104/211819293-873643f6-9195-4077-aaa8-f6c1cbde1e4a.png)

In Spotler, under _Campaigns > Overview_, you can see then number of the times the Campaign is triggered.

![image](https://user-images.githubusercontent.com/8554104/211957396-6b9c1479-e2e5-468c-9250-efe1f30399d2.png)

### Stop Campaign

Sometimes we want to stop an already running Campaign. For example, when a _'New Customer Journey'_-Campaign is started, but the customer canceled the purchase.

We can stop Campaign the same way we started a Campaign, by creating a _[Spotler Job](https://github.com/AutomateValue/Support/wiki/Spotler-Jobs)_.

Create a _Spotler Job_ with the operation **Stop Automation**.

We select the Customer or Lead and the Campaign we want to stop. Press **Save** to create the _Spotler Job_. This will trigger the Campaign to stop.
