Parade Shirt Tracker

A single-file web app for dance studios to track parade shirt orders: who ordered what size, what they've paid, what's been handed out, and how many of each size to order from the vendor. No account, install, or internet connection needed. Just open the HTML file in a browser. Made with the help of Claude.

Features
Family orders. Each order has the dancer's first and last name, a class or group, and contact info. The dancer's shirt has its own size and quantity (for a kid who wants two). There are also four slots for Adult 1, Adult 2, Adult 3, and Adult 4, each with a size. No names or genders are stored for adults.
Events. Every order belongs to an event, such as "2026 Christmas Parade" or "2027 Thanksgiving Parade". One file holds every year, and a dropdown at the top filters everything by event.
Prices per event. Youth and adult prices are set per event, so changing this year's price never changes last year's totals.
Payments and delivery. Add payments as they come in, see each family's balance, and mark orders delivered.
Vendor size totals. See how many of each size to order, for one event or all events.
Search and filters. Search by dancer name or class. Filter to unpaid or not-yet-delivered orders.
Edit any record. Fix a wrong size, name, or amount in place without creating a duplicate.
Saves automatically. Orders are kept in the browser. In Chrome or Edge you can also connect a data file that updates itself after every change.
CSV export and import. Export one event or all events to a spreadsheet. Import a CSV to update existing orders and add new ones, with a review step before anything changes.
Getting started
Save parade-shirt-tracker-standalone.html somewhere you can find it (a shared folder works well).
Double-click it to open it in your browser.
Open the Add order tab, enter the event, the dancer's name, and the shirt sizes, then tap Save order.
Go to Sizes & tools, tap Create data file, and choose where to save it (Chrome or Edge only; see Saving your data).
Set your youth and adult shirt prices on the Sizes & tools tab. The defaults are $18 youth and $20 adult.
Using the app
Orders tab

Shows each order as a card with the dancer, class, shirts, total, balance, and delivery status.

Button	What it does
Add payment	Adds the amount you typed to what the family has paid. Payments are added to a running total; there is no payment-by-payment history.
Mark delivered / Undo delivered	Toggles delivery status.
Edit	Opens the order in the form so you can correct anything.
Delete	Tap once, then tap again to confirm.
Add order tab

Fill in the event, dancer name, class, contact, shirt sizes, amount paid, delivery status, and notes. A live total and balance show as you go. The event field suggests events you've already used, which helps keep spellings consistent. A new event name creates the event.

When you tap Edit on an order, this tab becomes Edit order and the button reads Update order. Saving replaces that record rather than adding a new one.

Sizes & tools tab
Shirts to order from vendor: totals by size for the selected event.
Prices: youth and adult prices for the selected event. With "All events" selected, these edit the defaults used for brand-new events. A new event copies the defaults when its first order is saved.
Data file: create, open, or reconnect the automatic data file.
Spreadsheet: export and import CSV files.
Event dropdown

The dropdown at the top controls the order list, the stats, the size totals, the prices shown, and CSV export. Orders that have no event show under "No event assigned" until you edit them.

Saving your data

There are two layers of saving:

Browser storage (always on). Orders are saved in the browser you used. This is private to that browser and profile, and it is lost if you clear site data or use a different browser or computer.
Data file (optional, Chrome or Edge on a computer). Tap Create data file to choose a .json file. After that, every change rewrites it automatically. Next time, tap Open data file (or Reconnect if the app shows it) to pick up where you left off.

Notes on the data file:

Opening a file that already contains orders loads them into the app.
Opening an empty or new file writes the orders currently on screen into it.
The file holds all events and prices, so you keep using the same file year after year.
Safari, Firefox, and phones can't update a file automatically. The app still works and saves in the browser. Use Export CSV to make backups.
CSV export and import
Export

Tap Export CSV on the Sizes & tools tab. It exports the event selected at the top, or all orders if "All events" is selected. The file name includes the event, for example parade-shirts-2027-thanksgiving-parade.csv.

Columns: First name, Last name, Class, Contact, Dancer size, Dancer qty, Adult 1 size, Adult 2 size, Adult 3 size, Adult 4 size, Paid, Delivered, Notes, Event, ID, Total, Owed

Import and updating records

Import reads a CSV by column name, so the column order doesn't matter. Only First name and Last name are required.

A row that matches an existing order updates that order. It matches by ID first, then by event plus first and last name.
A row that matches nothing is added as a new order. If its Event cell is blank, it uses the event currently selected at the top.
Only the columns present in the CSV are changed, so a CSV with just names and sizes won't erase payments or notes.
Before anything changes, the app shows a review, such as Lopez, Mia: Dancer size YM → YS, with counts of records to update, new, and unchanged. Tap Apply changes to confirm or Cancel to discard.
Total and Owed are calculated and are ignored on import.

Fixing mistakes in bulk: export, correct the cells in your spreadsheet, save as CSV, and import. Updated rows replace the old values and no duplicates are created.

Size codes

Sizes in a CSV must be one of these codes (not case-sensitive); anything else is treated as blank.

Youth	Adult
YXS, YS, YM, YL, YXL	AS, AM, AL, AXL, A2XL, A3XL

Delivered counts as delivered if it starts with "y" (for example, yes). Dancer qty defaults to 1.

Yearly workflow
Open the same data file you used last year.
Add your first order for the new event, such as "2027 Thanksgiving Parade". The event appears in the dropdown automatically.
Set that event's prices on the Sizes & tools tab.
When orders close, use Shirts to order from vendor for your vendor count.
When the event is over, export that event's CSV as a record. Old events stay in the file and keep their own prices.
Known limitations
Not a shared live database. If two people edit separate copies at the same time, whoever saves last overwrites the other. Have one person enter orders, or take turns and reopen the data file before editing.
No renaming or deleting an event as a whole. To fix an event name, edit the orders that use it. An event disappears from the dropdown once it has no orders.
Payments are a running total. There is no list of individual payments or dates.
Adults are not named. Adult 1–4 hold sizes only.
Prices apply per event, by size group. All youth sizes share one price and all adult sizes share one price.
Data is stored unencrypted in the browser and in any data file or CSV you create. These files contain names and contact information, so store and share them accordingly.
Privacy

Everything stays on your device. The app makes no network requests and sends nothing anywhere. The only data leaving the browser is files you choose to create or export.

Troubleshooting
Problem	What to try
"Create data file" and "Open data file" are missing	Use Chrome or Edge on a computer. Other browsers can still use the app with browser storage and CSV export.
The app shows "Reconnect"	Tap it and allow access to the file. Browsers ask for permission again after a restart.
Orders disappeared	Check that you're in the same browser and profile, then use Open data file or import your latest CSV.
An imported row was added as new instead of updating	The name or event didn't match an existing order. Include the ID column from an export, or fix the spelling, and import again.
An event is missing from the dropdown	It has no orders. Add or edit an order with that event name.
