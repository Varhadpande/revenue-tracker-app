# Revenue Tracker: Power Platform Solution

A Power Platform solution built with **Power Apps, SharePoint, Power Automate and Power BI**. It captures workshop and training revenue data, publishes it to a SharePoint list through an admin-controlled step, and shows live revenue analytics inside the app.

---

## Table of Contents
1. [Overview](#overview)
2. [Architecture](#architecture)
3. [App Screens](#app-screens)
4. [Key Logic](#key-logic)
5. [SharePoint List Schema](#sharepoint-list-schema)
6. [Power BI Report](#power-bi-report)
7. [Power Automate Flow](#power-automate-flow)
8. [Setup Guide](#setup-guide)
9. [Achievements](#achievements)
10. [Known Limitations and Improvements](#known-limitations-and-improvements)

---

## Overview
Users register training engagements in a Canvas App. Entries are held in a local collection, where they can be edited or deleted. An admin then publishes them to a SharePoint list. Power BI reads the list and shows revenue by city and by department. Those visuals are embedded back in the app, and a button triggers a Power Automate flow to refresh the dataset.

## Architecture
Power Apps (Canvas)
Registration form → CustomerData collection (draft)
│ Admin password pop-up → ForAll + Patch
▼
SharePoint List: Revenue Tracker
│
▼
Power BI Desktop → Power BI Service (workspace, dashboard, tiles)
▲ │
│ Refresh a dataset │ tiles embedded
Power Automate (Power Apps V2) ◄── Power App Home Screen


## App Screens

| Screen | Purpose |
|---|---|
| **HomeScreen** | Registration button, Refresh Data button, and two embedded Power BI tiles (Total Revenue by City and by Department) |
| **EntryScreen** | Data entry form, gallery of draft records, and Admin publish pop-up |
| **EditScreen** | Edit start date, end date and duration for a selected draft record |

## Key Logic

### Dependent form fields
There are 10 fields: Customer, Student, City, Branch, StartDate, EndDate, Department, Application, Duration and FeesPerHour. Only **Customer** is editable at first. Each later field stays disabled until the one before it is filled:
DisplayMode = If(IsBlank(CustomerInput.Text), DisplayMode.Disabled, DisplayMode.Edit)


### Cascading dropdowns
- **City:** Bengaluru, Chennai, Hyderabad, Pune, Mumbai, Delhi.
- **Branch** depends on the city (for example Bengaluru → B1, B2, B3), using `Switch(CityDrop.Selected.Value, ...)`.
- **Department:** Finance, Admin, HR, IT, Sales, Marketing.
- **Application:** PowerBI, PowerApps, Power Automate, Excel, VBA, PowerPoint, Office 365.

### Auto-calculated duration (8 hours per day)
"Duration: " & If(Or(IsBlank(StartDate), IsBlank(EndDate)), 0,
DateDiff(StartDate.SelectedDate, EndDate.SelectedDate, TimeUnit.Days) + 1) * 8 & " Hours"


### Fees per hour by application

| Application | Fee/hour |
|---|---|
| PowerBI | 250 |
| PowerApps | 240 |
| Power Automate | 230 |
| Office 365 | 200 |
| VBA | 185 |
| Excel | 180 |
| PowerPoint | 175 |

### Draft collection and gallery
- **Submit** adds the record to the `CustomerData` collection with `Collect(...)`, then resets all inputs.
- A vertical gallery shows the drafts. The trash icon uses `Remove(CustomerData, ThisItem)`. The pen icon opens the edit screen.
- On the edit screen, **Save** updates the dates and duration with `Patch(CustomerData, CustomerGallery.Selected, {...})`.

### Admin-controlled publish
1. The Admin button sets a context variable (`appear = true`) and shows a pop-up.
2. The submit button stays disabled until the password check passes.
3. On submit, `ForAll(CustomerData, Patch('Revenue Tracker', Defaults('Revenue Tracker'), {...}))` writes every draft to SharePoint.
4. The collection is cleared, the password box reset, and the user returns to the home screen.

The duration text (for example `"Duration: 16 Hours"`) is converted to a number before saving:
Value(Index(Split(Duration, " "), 2).Value)


## SharePoint List Schema
**List name:** `Revenue Tracker`

| Column | Source |
|---|---|
| Title | Customer |
| Student | Student name |
| City, Branch | Dropdowns |
| StartDate, EndDate | Date pickers |
| Duration | Numeric hours |
| Department, Application | Dropdowns |
| FeesPerHour | Numeric |

## Power BI Report
- Connects to the SharePoint list from Power BI Desktop.
- **Visuals:** Total Revenue by City and Total Revenue by Department (bar and pie).
- **DAX measure:**
```DAX
Total Revenue =
SUMX(
    'Revenue Tracker',
    'Revenue Tracker'[Duration] * 'Revenue Tracker'[FeesPerHour]
)
```
- Published to a Power BI Service workspace, with both visuals pinned to a dashboard.
- **Semantic model credentials:** OAuth2 authentication, Organizational privacy level.
- The dashboard tiles are embedded in the Power App home screen.

## Power Automate Flow
- **Trigger:** Power Apps (V2).
- **Action:** *Refresh a dataset* pointing at the Revenue Tracker workspace and semantic model.
- **Called from the app:** `RevenueTrackerFlow.Run()` on the Refresh Data button.

## Setup Guide
1. Create the `Revenue Tracker` SharePoint list with the columns above.
2. Build the Power BI report on the list, add the `Total Revenue` measure and publish it to a workspace.
3. Create a dashboard and pin the two visuals.
4. Set the semantic model credentials (OAuth2, Organizational).
5. Create the Power Automate flow (Power Apps V2 + Refresh a dataset).
6. Build the Canvas App. Add the Power BI tiles, connect the SharePoint list, and add the flow to the Refresh button.
7. Test the full path: register → edit → admin publish → refresh → view updated tiles.

## Achievements
- Dependency-driven form that prevents partial submissions.
- Draft storage with edit and delete before final save.
- Password-guarded bulk publishing with `ForAll` + `Patch`.
- Power BI analytics embedded in the app.
- One-click dataset refresh through Power Automate.

## Known Limitations and Improvements
- **Security:** A password checked inside the app can be read by anyone with edit access. Use an Entra ID security group or a role flag in SharePoint for admin access.
- **Draft persistence:** Collections are lost when the app closes. Use `SaveData` and `LoadData` to keep drafts.
- **Fee table:** Move the hardcoded fee table into a SharePoint list or Dataverse table.
- **Duration:** Store duration as a number and format it only for display, which removes the text parsing.
- **Validation:** Check that the end date is not before the start date.
- **Other options:** Replace the hardcoded city and branch lists with lookup tables, and add a Power BI date slicer.

## Screenshots
Add images of the home screen, entry form, edit screen, admin pop-up, SharePoint list and Power BI dashboard here.
