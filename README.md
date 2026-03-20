# PFT

A personal finance tracking system built to monitor income, expenses, and subscriptions on a monthly basis. The full system was built in Google Sheets, then the data was visualized in Power Bi, and lastly used an n8n autoamtion to make it accessible on my phone.

## Features

- Separate transaction logs for income, expenses, and subscriptions
- Monthly summary sheet showing total income, expenses, and remaining balance per month
- n8n automation for on-demand mobile access via button trigger
- Power BI dashboard with category-based spending by month and income vs. expenses over time

## Tech Used 

- Google Sheets
- Power Bi
- n8n

## Google Sheets
The first thing I did was create a sheet with multiple pages (Main, Income, Expenses, and Subscriptions). The income, expenses, and subscriptions sheets are just for holding records while the main sheet was for a table to show the numbers of the table. I used formulas to get the sum of the numbers into the main sheet part.

### Main Sheet + Fomrulas
<img width="632" height="382" alt="image" src="https://github.com/user-attachments/assets/078c1c24-dc08-4e1e-847d-87b78c505338" />

Formulas Used to get the data across the pages were:

 - Income - =SUMIFS(Income!B:B, Income!D:D, ">="&DATE(2026, ROW()-3, 1), Income!D:D, "<="&EOMONTH(DATE(2026, ROW()-3, 1),0))
 - Expenses - =SUMIFS(Expenses!B:B, Expenses!D:D, ">="&DATE(2026, ROW()-3, 1), Expenses!D:D, "<="&EOMONTH(DATE(2026, ROW()-3, 1),0))
 - Subscriptions - =SUMIFS(Subscriptions!B:B, Subscriptions!D:D, "<="&EOMONTH(DATE(2026,ROW()-3,1),0))
 - Left - =C4-D4-E4

## Power Bi
For Power Bi, I had to add the data from my Google Sheet and transform it to remove all the unneeded columns and rows. Once that was done, I added multiple visuals showing the data to make it easier to understand.



## n8n

Lastly was the n8n automation which grabbed all of the data from the google sheets and made it easy to see on mobile so I dont have to access the Google Sheet all the time. I actually made two automations, one for adding records to the sheets and one for displaying them to my phone. Here are screenshots of both of the automations:

### Addition Automation
<img width="887" height="711" alt="image" src="https://github.com/user-attachments/assets/0b7b6df9-fbd2-4fa7-be87-598ff640d1d1" />

### Checker Automation
<img width="714" height="213" alt="image" src="https://github.com/user-attachments/assets/0032063d-7d4b-46e6-b867-39a6b8f2f290" />

