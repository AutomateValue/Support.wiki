# Spotler Jobs

Spotler Jobs (NL: Spotler Taken) are the core of the connector, SpotlerAutomate. They are being used to give a command to the connector to execute a task.

The connector uses Jobs to execute operations in Spotler, but you can also create them yourself. You can create Jobs manual in the UI, but also create them in Processes or Workflows/(Cloud)Flows to customize and extend Dynamics 365.

You can use Spotler Jobs in Workflows, Business Process Flows, Power Automate and Plugins to fully automate actions in Spotler.

## View Spotler Jobs

Spotler Jobs are often run for a Contact, Lead or Account. Also Marketing Lists can have Spotler Jobs.

When you have one of these records open, you can view Spotler Jobs under _Related > Spotler Jobs_.

![image](https://user-images.githubusercontent.com/8554104/212004592-7fa08c69-84cf-48b1-8629-6675ddc41ca7.png)

By clicking on Spotler Jobs a list will open with all the related Spotler Jobs with their status.

![image](https://user-images.githubusercontent.com/8554104/212005162-b5d6dc7b-9726-4051-94e1-0c30bada5644.png)

By clicking on the name of the Spotler Job (or double clicking the row) it will open and details about the processing are shown.

![image](https://user-images.githubusercontent.com/8554104/212005624-572f741d-c6f4-4204-a5db-954da459ad08.png)

## Create Spotler Job

At the same place where you can [view the Spotler Jobs](#view-spotler-jobs), you can also create a new Spotler Job.

Press **+ New Spotler Job** to create a new Spotler Job.

This will open the form to create a new Spotler Job. You can select the [operation](#operations) you want to execute and the parameters for the operation.

Press **Save** or **Save & Close** to create the _Spotler Job_. This will trigger the Job to start executing.

### Operations

Every _Spotler Job_ needs to have an _operation_. An _operation_ is the action that needs to be executed. The following operations are available.

| Operation                                                                                              | Parameters                                                                                                                                                                        | Description                                                                                                                                                                                                                                                  | Choice Value |
|--------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------|
| Sync Contact                                                                                           | <ul><li>Customer or Lead</li></ul>                                                                                                                                                | Sync the selected Customer or Lead as _Contact_ to Spotler.                                                                                                                                                                                                  | 480000006    |
| [Start Automation](https://github.com/AutomateValue/Support/wiki/Trigger-Automations#start-automation) | <ul><li>Customer or Lead</li><li>Automation</li><li>[Automation Fields](https://github.com/AutomateValue/Support/wiki/Trigger-Automations#automation-fields) (optional)</li></ul> | For the selected Customer or Lead, start the Automation or Campaign in Spotler.                                                                                                                                                                               | 480000001    |
| [Stop Automation](https://github.com/AutomateValue/Support/wiki/Trigger-Automations#stop-automation)   | <ul><li>Customer or Lead</li><li>Automation</li>_or_<li>AutomationContactId</li></ul>                                                                                             | For the selected Customer or Lead, stop the Automation or Campaign in Spotler.                                                                                                                                                                                | 480000002    |
| Refresh Automations                                                                                    | None                                                                                                                                                                              | Check the available Automations and Campaign in Spotler and update them in Dynamics 365, so that they can be selected for the _'Start/Stop Automation'_-operation. <br/><br/>💡Tip: Twice a day, Automations are already being synchronized to Dynamics 365. | 480000004    |
| Add Tag                                                                                                | <ul><li>Customer or Lead</li><li>Tag</li></ul>                                                                                                                                    | For the selected Customer or Lead, add the Tag. <br/><br/>💡Tip: If no selected Customer or Lead, the Tag will still be added to Spotler. | 480000009    |
| Remove Tag                                                                                             | <ul><li>Customer or Lead</li><li>Tag</li></ul>                                                                                                                                    | For the selected Customer or Lead, remove the Tag/Score. | 480000010    |
| Set Score                                                                                              | <ul><li>Customer or Lead</li><li>Score Name</li><li>Score Value</li></ul>                                                                                                         | For the selected Customer or Lead, Set the Score with the given Value. Value must be a number. | 480000011    |
| Increase Score (+)                                                                                     | <ul><li>Customer or Lead</li><li>Score Name</li><li>Score Value</li></ul>                                                                                                         | For the selected Customer or Lead, Increase the Score with the given Value. Value must be a positive number. | 480000012    |
| Decrease Score (-)                                                                                     | <ul><li>Customer or Lead</li><li>Score Name</li><li>Score Value</li></ul>                                                                                                         | For the selected Customer or Lead, Decrease the Score with the given Value. Value must be a positive number. | 480000013    |
| Anonymize Contact                                                                                      | <ul><li>Customer or Lead</li></ul>                                                                                                                                                | For the selected Customer or Lead, anonymize the Contact in Spotler.                                                                                                                                                                                         | 480000008    |
| Deactivate Contact                                                                                     | <ul><li>Customer or Lead</li></ul>                                                                                                                                                | For the selected Customer or Lead, make the Contact in Spotler inactive. <br/><br/> ⚠️ Warning: You can <strong>not</strong> re-active it again!                                                                                                              | 480000005    |
| Purge Contact                                                                                          | <ul><li>Customer or Lead</li></ul>                                                                                                                                                | For the selected Customer or Lead, clear out the Contact data in Spotler. <br/><br/>💡Tip: When you delete a contact or make it inactive, this operation will already run.                                                                                   | 480000007    |
| Sync List                                                                                              | <ul><li>Marketing List</li></ul>                                                                                                                                                  | Sync the selected Marketing List to as _Dynamic List_ in Spotler.                                                                                                                                                                                            | 480000000    |
| Add Contact to List                                                                                    | <ul><li>Marketing List</li><li>Customer or Lead</li></ul>                                                                                                                         | Add the selected Customer or Lead to _Dynamic List_ in Spotler. _Dynamic List_ must already exist for this to work. <br/><br/>💡Tip: This is already run when you add a contact to a Marketing List.                                                         | 480000003    |
