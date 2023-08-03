# Bulk Mailings

To do bulk mailings, like a Newsletter, Spotler has the [Mailing module](https://helpcenter.spotler.nl/hc/en-us/articles/360008482993-Introduction-Mailings-).

The information about these bulk mailings can be viewed in multiple ways inside of Dynamics 365. Each email send to a recipient from the mailing can be stored as an Email Activity for the specified Contact, Lead or Account. For each bulk mailing a Campaign is created in Dynamics 365 with insights about the mailing. Interactions with this mailing like Opens, Clicks, Bounces and Unsubscribes, are stored as Campaign Responses.

Which information is being stored in Dynamics 365 is configurable:

- Create Email/Phone Activities for Bulk Mailings? Yes/No
- Create Campaign for Bulk Mailings? Yes/No
- Create Campaign Responses for Bulk Mailings? Opens/Clicks/Bounces/Unsubscribes

See the following chapters for more details:

* **[Campaign](#campaign)**
* **[Campaign Responses](#campaign)**

---

## Campaign

Campaigns traditionally are being used to do bulk mailings within Dynamics 365. We now use Spotler [Mailing](https://helpcenter.spotler.nl/hc/en-us/articles/360008482993-Introduction-Mailings-) to distribute the emails to recipients, but we still use Campaign in Dynamics 365 to store insights and interactions about the bulk mailing.

When you have created a new Mailing in Spotler and it has started distributing the emails to recipients, a new Campaign will be created in Dynamics 365 by the connector. The name of the Campaign is the same as the name of the Mailing.

TODO: How to mark a Campaign as a Bulk Mailing sent by Spotler?

### Insights

In a Campaign you can see the following information about the mailing:

| Display Name            | Name                    | Data type       | Description                                        |
| ----------------------- | ----------------------- | --------------- | -------------------------------------------------- |
| # Sent                  | dh_SentCount            | Whole Number    | Total number of emails sent |
| # Hard Bounces          | dh_HardBounceCount      | Whole Number    | Number of unique recipients whose email address generated a hard bounce |
| # Soft Bounces          | dh_SoftBounceCount      | Whole Number    | Number of unique recipients whose email address generated a soft bounce |
| # Total Bounces         | dh_BounceCount          | Whole Number 🔢 | Number of unique recipients whose email address generated a hard or soft bounce |
| # Successful Deliveries | dh_DeliveryCount        | Whole Number    | Number of emails that were delivered to recipients’ inboxes, calculated by subtracting hard and soft bounces from the total number of emails sent |
| # Opens                 | dh_OpenCount            | Whole Number    | Number of unique recipients who opened the email. An email is considered opened if the measuring pixel is downloaded or if a trackable link is clicked. |
| # Rendered Opens        | dh_RenderedOpenCount    | Whole Number    | Number of unique recipients who have downloaded the measuring pixel in the email. Clicked links are not counted. |
| # Clicks                | dh_ClickCount           | Whole Number    | Number of unique recipients who clicked through via the email                    |
| # Conversion Clicks     | dh_ConversionClickCount | Whole Number    | Number of unique recipients who clicked on a conversion link                     |
| # Unsubscribes          | dh_UnsubscribeCount     | Whole Number    | Number of unique recipients who unsubscribed (through an unsubscribe form, list-unsubscribe header, or spam alert) |
| **KPI's**               |                         |                 |                                                    |
| Delivery Rate (%)       | dh_DeliveryRate         | Decimal 🔢      | Percentage emails that were delivered to recipients’ inboxes, calculated by subtracting bounces from the number of emails sent, then dividing that number by emails sent. |
| Bounce Rate (%)         | dh_BounceRate           | Decimal 🔢      | Percentage of emails that cannot reach a recipient’s mailbox and get redirected back to a sender |
| Open Rate (%)           | dh_OpenRate             | Decimal 🔢      | Percentage unique recipients that opened the email out of those who received it (OR) |
| Click-Through Rate (%)  | dh_ClickThroughRate     | Decimal 🔢      | Percentage unique recipients that clicked on a link in the email out of those who received it (CTR) |
| Click-To-Open Rate (%)  | dh_ClickToOpenRate      | Decimal 🔢      | Percentage unique recipients that clicked on a link in the email out of those who opened it (CTOR) |
| Conversion Rate (%)     | dh_ConversionRate       | Decimal 🔢      | Percentage unique recipients that clicked on a conversion link out of those who received the email (CR) |
| Conversion Click-To-Open Rate (%) | dh_ConversionClickToOpenRate | Decimal 🔢      | Percentage unique recipients that clicked on a conversion link out of those who opened the email (CCTOR) |
| Unsubscribe Rate (%)    | dh_UnsubscribeRate      | Decimal 🔢      | Percentage unique recipients that unsubscribed from the email list (permission) out of those who received it |

🔢 = Calculated field

## Campaign Responses

