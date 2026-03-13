Please see this file to view the CRC Cards: [CMPUT 301-CRC Cards.pdf](https://github.com/user-attachments/files/25561541/CMPUT.301-CRC.Cards.pdf)

### User

| Responsibilities                                                        | Collaborators                        |
|-------------------------------------------------------------------------|--------------------------------------|
| Maintain device-based identity                                          | FirebaseRepository                   |
| Store and update profile info (name, email, phone)                      | User                             |
| Manage notification preferences                                         | NotificationService                  |
| **[ENTRANT]** Join/leave waiting list, accept/decline invitation        | Event, WaitingList                   |
| **[ENTRANT]** View/filter events and event history                      | Event                                |
| **[ENTRANT]** Scan QR code to access event                              | QRCodeService (TBD)                        |
| **[ORGANIZER]** Create/update/delete events and set registration period | Event                                |
| **[ORGANIZER]** Upload poster, enable/disable geolocation               | ImagesViewActivity, GeolocationService     |
| **[ORGANIZER]** View waiting list and entrant map locations             | WaitingList, GeolocationService      |
| **[ORGANIZER]** Draw lottery winners and replacement entrants           | LotteryService (TBD)                       |
| **[ORGANIZER]** Send notifications and export enrolled list             | NotificationService (TBD), CSVExportService (TBD)|
| **[ADMIN]** Browse and remove events, profiles, images, organizers     | Event, User, ImageService         |
| **[ADMIN]** Review notification logs                                    | NotificationService, LogService      |


---

### Event

| Responsibilities                          | Collaborators |
|-------------------------------------------|---------------|
| Know name, description, date, time, location | —          |
| Know capacity and registration window     | —             |
| Track waiting list, invited users, entrants | User        |
| Know organizer (by ID)                    | User          |
| Know if location is enforced              | —             |


---

### AdminHomeActivity

| Responsibilities                        | Collaborators              |
|-----------------------------------------|----------------------------|
| Display admin navigation menu           | —                          |
| Navigate to organizer, event, user, image, and export screens | OrganizerListActivity, EventsListActivity, UserListActivity, ImagesViewActivity, ExportNotificationsActivity |
| Navigate to profile                     | ProfileActivity            |


---

### CreateEditEventActivity

| Responsibilities                                      | Collaborators                                |
|-------------------------------------------------------|----------------------------------------------|
| Display form for creating or editing an event         | —                                            |
| Validate and save new event to Firestore              | FirebaseFirestore                            |
| Update or delete existing event in Firestore          | FirebaseFirestore                            |
| Pick and encode event poster image                    | —                                            |
| Toggle geolocation and waitlist settings              | —                                            |
| Navigate to event details, waitlist, and entrant tabs | EventDetailsOrganizer, EventWaitlistTab, EventEntrantOrganizer |
| Navigate back to organizer home                       | OrganizerHomeActivity                        |

---


### HomeActivity

| Responsibilities                              | Collaborators                        |
|-----------------------------------------------|--------------------------------------|
| Display and browse list of events             | Event, EventArrayAdapter             |
| Fetch events from Firestore                   | FirebaseFirestore                    |
| Filter events by interest and date range      | FilterEventsFragment, Event          |
| Navigate to event details                     | EventDetailsActivity                 |
| Navigate to profile, history                  | ProfileActivity, EventHistoryActivity |
| Know the current user	|	CurrentUser		|

---


### StartActivity

| Responsibilities                                      | Collaborators                                      |
|-------------------------------------------------------|----------------------------------------------------|
| Check if user is already logged in                    | FirebaseAuth, FirebaseFirestore                    |
| Load user role and route to appropriate home screen   | AdminHomeActivity, HomeActivity                    |
| Route new or returning users to login or registration | LoginActivity, NewUserActivity                     |
| Store and check first-sign-in preference              | —                                                  |

---


### LoginActivity

| Responsibilities                        | Collaborators   |
|-----------------------------------------|-----------------|
| Collect and validate email and password | —               |
| Authenticate user via Firebase          | FirebaseAuth    |
| Navigate to home or new user screen     | StartActivity, NewUserActivity |

---

### ProfileActivity

| Responsibilities                        | Collaborators                       |
|-----------------------------------------|-------------------------------------|
| Display current user's profile info     | CurrentUser, User                   |
| Edit and save profile to Firestore      | FirebaseFirestore, EditProfileFragment |
| Delete profile from Firestore and Auth  | FirebaseAuth, FirebaseFirestore     |
| Sign out user and clear session         | FirebaseAuth, CurrentUser           |
| Navigate to home based on role          | HomeActivity, AdminHomeActivity     |
| Navigate to new user screen on delete  | NewUserActivity                     |

---


### WaitingList

| Responsibilities                              | Collaborators                    |
|-----------------------------------------------|----------------------------------|
| Add/remove entrants                           | User, Event                      |
| Maintain and enforce max entrant count        | Event                            |
| Track entrant join location (if enabled)      | GeolocationService, FirebaseRepository |

---

### LotteryService

| Responsibilities                              | Collaborators                    |
|-----------------------------------------------|----------------------------------|
| Randomly sample N entrants from waiting list  | WaitingList, Event               |
| Handle redraws on decline/cancel              | WaitingList, NotificationService |

---

### NotificationService

| Responsibilities                              | Collaborators                    |
|-----------------------------------------------|----------------------------------|
| Send win, lose, and broadcast notifications   | User                             |
| Log all notifications                         | LogService, FirebaseRepository   |
| Respect user opt-out settings                 | User                             |

---

### QRCodeService

| Responsibilities                              | Collaborators |
|-----------------------------------------------|---------------|
| Generate unique QR code for event             | Event         |
| Decode scanned QR to retrieve event           | Event         |

---

### ImageService

| Responsibilities                              | Collaborators                    |
|-----------------------------------------------|----------------------------------|
| Upload, update, and delete event posters      | Event, FirebaseRepository        |
| Provide image browsing for admin              | User                             |

---

### LogService

| Responsibilities                              | Collaborators         |
|-----------------------------------------------|-----------------------|
| Record notification logs                      | NotificationService   |
| Provide admin access to logs                  | User                  |


---

### WaitlistAdapter

| Responsibilities                              | Collaborators   |
|-----------------------------------------------|-----------------|
| Display waitlist users in a list              | WaitlistUser    |
| Decode and render user profile images         | WaitlistUser    |
| Handle remove button clicks                   | WaitlistUser    |



---

### WaitlistUser

| Responsibilities                        | Collaborators |
|-----------------------------------------|---------------|
| Know user ID, name, and profile image   | —             |

---

### OrgHomeActivity

| Responsibilities                        | Collaborators                          |
|-----------------------------------------|----------------------------------------|
| Display organizer navigation menu       | CurrentUser, User                      |
| Navigate to create event or events list | CreateEditEventActivity, EventsListActivity |
| Navigate to profile                     | ProfileActivity                        |

---

### OrganizerListAdapter

| Responsibilities                        | Collaborators                    |
|-----------------------------------------|----------------------------------|
| Display list of organizers              | User                             |
| Handle delete organizer with confirmation | OrganizerListActivity          |

---

### OrganizerListActivity

| Responsibilities                              | Collaborators                  |
|-----------------------------------------------|--------------------------------|
| Display list of organizers                    | User, OrganizerListAdapter     |
| Load organizers with ORGANIZER role           | FirebaseFirestore              |
| Remove organizer and their events             | FirebaseFirestore              |

---

### OrganizerHomeActivity

| Responsibilities                              | Collaborators              |
|-----------------------------------------------|----------------------------|
| Display organizer home screen                 | —                          |
| Navigate to create/edit event                 | CreateEditEventActivity    |
| Navigate to events list                       | —                          |

---

### FilterEventsFragment

| Responsibilities                            | Collaborators |
|---------------------------------------------|---------------|
| Display filter form for interests and dates | —             |
| Return filter inputs to parent activity     | HomeActivity  |

---

### EditProfileFragment

| Responsibilities                              | Collaborators                    |
|-----------------------------------------------|----------------------------------|
| Display profile edit form with current values | User                             |
| Save updated profile fields to Firestore      | FirebaseFirestore, CurrentUser   |
| Return updated values to parent activity      | ProfileActivity                  |

---

### EventArrayAdapter

| Responsibilities                              | Collaborators          |
|-----------------------------------------------|------------------------|
| Display event name, date, and registration end | Event                 |
| Fetch and display organizer name by ID        | FirebaseFirestore, User |

---

### EventDetailsActivity

| Responsibilities                              | Collaborators              |
|-----------------------------------------------|----------------------------|
| Display event details (name, date, location)  | Event, FirebaseFirestore   |
| Join or leave event waiting list              | User, FirebaseFirestore     |
| Enforce waitlist capacity                     | Event                      |
| Display waitlist to user                      | User, CurrentUser          |

---

### EventDetailsOrganizer

| Responsibilities                              | Collaborators                                          |
|-----------------------------------------------|--------------------------------------------------------|
| Display event details for organizer           | FirebaseFirestore                                      |
| Show registration countdown                   | —                                                      |
| Generate and display QR code for event        | —                                                      |
| Navigate to waitlist, entrants, and edit screens | EventWaitlistTab, EventEntrantOrganizer, CreateEditEventActivity |

### CurrentUser

| Responsibilities                        | Collaborators |
|-----------------------------------------|---------------|
| Hold a single global instance of User  | User          |
| Provide get/set/clear access to session | —             |

---

### NewUserActivity

| Responsibilities                              | Collaborators                         |
|-----------------------------------------------|---------------------------------------|
| Collect and validate registration form        | —                                     |
| Create user account via Firebase Auth         | FirebaseAuth                          |
| Save new user to Firestore                    | FirebaseFirestore, User, CurrentUser  |
| Navigate to home based on role                | HomeActivity, OrgHomeActivity         |
| Navigate to login for existing users          | LoginActivity                         |

---

### EventWaitlistTab

| Responsibilities                              | Collaborators                    |
|-----------------------------------------------|----------------------------------|
| Display waitlist for a specific event         | WaitlistAdapter, WaitlistUser    |
| Allow organizer to remove entrants            | FirebaseFirestore                |

---

### EventEntrantOrganizer

| Responsibilities                              | Collaborators       |
|-----------------------------------------------|---------------------|
| Display confirmed entrants for an event       | User, FirebaseFirestore |
| Allow organizer to manage entrant status      | Event               |

---

### EventsListActivity

| Responsibilities                              | Collaborators                  |
|-----------------------------------------------|--------------------------------|
| Display list of all events                    | Event, EventArrayAdapter       |
| Fetch events from Firestore                   | FirebaseFirestore              |
| Navigate to event details                     | EventDetailsOrganizer          |

---

### EventHistoryActivity

| Responsibilities                              | Collaborators            |
|-----------------------------------------------|--------------------------|
| Display events user has joined or been selected for | User, FirebaseFirestore |
| Show selected and not-selected history        | Event                    |

---

### ImagesViewActivity

| Responsibilities                              | Collaborators       |
|-----------------------------------------------|---------------------|
| Browse all uploaded event images              | ImageService        |
| Allow admin to delete images                  | FirebaseFirestore   |

---

### UserListActivity

| Responsibilities                              | Collaborators       |
|-----------------------------------------------|---------------------|
| Display list of all users                     | User, FirebaseFirestore |
| Allow admin to remove users                   | FirebaseFirestore   |

---

### ExportNotificationsActivity

| Responsibilities                              | Collaborators         |
|-----------------------------------------------|-----------------------|
| Display notification logs                     | LogService            |
| Export notification data                      | CSVExportService      |

---

### GeolocationService

| Responsibilities                              | Collaborators  |
|-----------------------------------------------|----------------|
| Retrieve device location                      | —              |
| Validate entrant location against event area  | Event          |
| Provide location map data for organizer       | WaitingList    |

---

### FirebaseRepository

| Responsibilities                              | Collaborators       |
|-----------------------------------------------|---------------------|
| Persist and retrieve users, events, images    | User, Event         |
| Provide a single access point to Firestore    | FirebaseFirestore   |

---

### CSVExportService

| Responsibilities                              | Collaborators  |
|-----------------------------------------------|----------------|
| Export enrolled entrant list as CSV           | Event, User    |
| Provide downloadable file to organizer        | —              |

