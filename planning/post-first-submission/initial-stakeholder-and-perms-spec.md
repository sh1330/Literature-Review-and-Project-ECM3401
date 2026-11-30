## Initial stakeholder and perms spec (v0.00001)

### Warden / Asst. Warden
Assumed they share the same permissions

| Functionality                           | Status      |
| --------------------------------------- | ----------- |
| View Accommodation availability         | Confirmed   |
| Create bookings on behalf of volunteers | Confirmed   |
| Approve or reject booking requests      | Confirmed   |
| Allocate rooms and beds                 | Confirmed   |
| Manage arrivals and departures          | Confirmed   |
| View volunteer accounts                 | Confirmed   |
| Manage physical keys                    | Confirmed   |
| Manage Door access codes                | Confirmed   |
| Add and manage buildings                | Confirmed   |
| Report maintenance issues               | Confirmed   |
| Log maintenance resolutions             | Confirmed   |
| General announcements? (comms)          | provisional |
| Directly message volunteers             | provisional |
### Active Volunteer

| Functionality                   | Status                                                                                      |
| ------------------------------- | ------------------------------------------------------------------------------------------- |
| View accommodation availability | Confirmed                                                                                   |
| Submit booking requests         | Confirmed                                                                                   |
| View own account info           | Confirmed                                                                                   |
| View outstanding fees           | provisional                                                                                 |
| view payment history            | provisional                                                                                 |
| make payments                   | provisional (existing payment method that needs to be kept?)                                |
| obtain key or access info       | Confirmed                                                                                   |
| Apply for G.G. funding          | provisional (not sure if this is a completely independent thing or specific for this accom) |
| Directly message wardens        | provisional                                                                                 |
| Receive general announcements   | provisional                                                                                 |
### Booking Clerks
assuming they dont create/approve bookings

| Functionality               | Status    |
| --------------------------- | --------- |
| Receive and record payments | Confirmed |
| Issue accommodation keys    | Confirmed |
| Manage arrivals             | Confirmed |
| Manage departures           | Confirmed |
### General Manager (Admin)

| Functionality                   | Status      |
| ------------------------------- | ----------- |
| View accommodation availability | Confirmed   |
| View payment stats              | Confirmed   |
| View accommodation statistics   | Confirmed   |
| Receive and record payments     | Provisional |
### Volunteer Coordinator

| Functionality                   | Status      |
| ------------------------------- | ----------- |
| Verify active volunteers        | Confirmed   |
| View accommodation availability | Confirmed   |
| Create bookings                 | Provisional |
### G.G. Fund admin

| Functionality                      | Status      |
| ---------------------------------- | ----------- |
| Process funding application        | Provisional |
| Record funding information         | Provisional |
| Review submitted application forms | Provisional |

not sure if the system will need this functionality of the GG fund admin, or if there is already a process for this

### Booking lifecycle
**Status:** Provisional

```mermaid
flowchart TD
    A["Volunteer verification"] --> B["View availability"]
    B --> C["Submit booking request"]
    C --> D{"Booking approved?"}
    D -->|No| E["Booking rejected"]
    D -->|Yes| F["Allocate room or bed"]
    F --> G["Make and record payment"]
    G --> H["Issue key or access details"]
    H --> I["Record arrival"]
    I --> J["Accommodation stay"]
    J --> K["Record departure"]
    K --> L["Booking completed"]
```
