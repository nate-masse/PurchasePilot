# PurchasePilot

Save a receipt while you have it, then find it again when you need to return an item, check a refund, or use a warranty. PurchasePilot keeps your purchase history in a local account on your Windows PC.

**[Download PurchasePilot for Windows x64](https://github.com/nate-masse/PurchasePilot/releases/latest)** · Under **Assets**, choose the setup executable. Run it, open PurchasePilot from the Start menu, and create a local account.

**Windows SmartScreen:** The current installer is unsigned, so Windows may display a “Windows protected your PC” warning if it does not recognize the download.

![PurchasePilot dashboard showing sample purchases, a pending refund, a monthly budget, and upcoming deadlines](screenshots/overview.png)

## From receipt to purchase history

Choose **Add Receipt** to scan with your camera, upload a photo or PDF, import an email, or enter a purchase manually. Camera capture supports automatic cropping. Review the suggested purchase details before saving. The **Receipt Library** keeps original files alongside linked purchases and protection plans.

The **Purchases** view lets you search, filter, sort by purchase date or amount, review totals, and edit records.

![Add Receipt options in PurchasePilot](screenshots/receipts.png)

![Compact purchase history with sample records](screenshots/purchases.png)

## Gmail receipt import

With the PurchasePilot Chrome extension enabled, open a receipt or transaction alert in Gmail. Click the green **PurchasePilot** button beside the email subject to import the conversation. Hover over the button to see **Add this conversation to PurchasePilot**.

![Red arrow pointing to the PurchasePilot button beside the Transaction Alert subject in Gmail](screenshots/gmail-import.png)

For automatic import, open **Settings → Gmail & data**, configure a Google Desktop OAuth client, and connect Gmail with read-only access. Automatic sync checks for new purchase mail while you are signed in. You can also import a saved .eml file directly.

## Spending and budgets

The dashboard brings spending trends, recent purchases, approaching deadlines, and pending refunds into one view. Open a summary card to see the underlying records. Set an overall spending limit or individual category limits for a day, week, month, quarter, half-year, year, or custom date range. Choose which purchases count and see when spending exceeds a limit.

![Budget view with sample spending and category limits](screenshots/budgets.png)

## Returns, refunds, and coverage

- **Returns & Refunds** tracks return windows and shows which refunds are pending or received.
- **Warranties** tracks coverage end dates. Import protection-plan documents and link them to purchases.
- **Cards & Policies** keeps card benefits and policy PDFs available when reviewing purchase protection or coverage.

<details>
<summary>View returns, warranties, and card policies</summary>

![Returns and upcoming deadlines](screenshots/returns.png)

![Warranty tracking and protection plans](screenshots/warranties.png)

![Cards and policy document library](screenshots/policies.png)

</details>

## Ask Scout

Open the pilot-cap button to ask about purchases, attach a receipt or policy document, or dictate a question. Scout can help find a purchase, review an attachment, or prepare purchase and budget forms for review. Scout uses an online service for messages, submitted attachments, and dictated audio.

![Ask Scout open alongside the dashboard](screenshots/scout.png)

## Account, data, and preferences

Enable authenticator-based two-step verification, export purchase records as JSON, or back up and restore purchases, receipt files, budgets, plans, and settings. Customize the startup view, purchase defaults, text size, contrast, and motion in **Settings**.

Built by Nate Masse and Arshaq Ahmed with Electron, Node.js, and SQLite for EGR 404, Building Tools with Generative AI. Screenshots use fictional purchases.
