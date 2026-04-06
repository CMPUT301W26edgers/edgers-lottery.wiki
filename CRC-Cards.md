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

----------------------------------------------------------------------------------

### AdminImagesViewAdapter

| Responsibilities | Collaborators |
|-----------------|---------------|
| Inflate image item layout for RecyclerView | RecyclerView |
| Bind image URL data to ImageView using Glide | Glide |
| Display images in a grid/list format | ImageView |
| Handle click to open image in fullscreen view | AdminImageFullscreenActivity |
| Pass image URL via Intent to fullscreen activity | Intent |
| Handle long-click to trigger delete confirmation dialog | AlertDialog |
| Delete image from Firebase Storage | StorageReference |
| Remove deleted image from dataset and update UI | RecyclerView |
| Show success/failure messages for deletion | Toast |

### AdminImagesViewAdapter.ViewHolder

| Responsibilities | Collaborators |
|-----------------|---------------|
| Hold reference to ImageView for each item | ImageView |
| Bind view components from layout | View |

### AppNotification

| Responsibilities | Collaborators |
|-----------------|---------------|
| Store user ID associated with notification | Timestamp |
| Store event ID associated with notification | Timestamp |
| Store event name for display purposes | Timestamp |
| Store notification type (SELECTED, NOT_SELECTED, JOINED_WAITLIST) | Timestamp |
| Track creation time of notification | Timestamp |
| Track read/unread status of notification | Timestamp |
| Provide getters and setters for all fields | Timestamp |
| Initialize default timestamp and unread state on creation | Timestamp |

### Comment

| Responsibilities | Collaborators |
|-----------------|---------------|
| Store unique comment ID | None |
| Store user ID associated with comment | None |
| Store event ID associated with comment | None |
| Store comment text content | None |
| Store timestamp of comment | None |
| Provide getters and setters for all fields | None |

### CommentArrayAdapter

| Responsibilities | Collaborators |
|-----------------|---------------|
| Inflate comment item layout for ListView | LayoutInflater |
| Bind Comment data to view components | Comment |
| Display comment text content | TextView |
| Display comment timestamp | TextView |
| Fetch username and profile image from Firestore using user ID | FirebaseFirestore |
| Load profile images into ImageView using Glide | Glide |
| Display default profile image if none exists | ImageView |
| Show username in UI | TextView |
| Determine if current user owns the comment | CurrentUser |
| Display delete button for owned comments | ImageButton |
| Handle delete button click with confirmation dialog | AlertDialog |
| Delete comment via service call | CommentService |
| Remove comment from adapter and refresh UI | ArrayAdapter |

### CurrentUser

| Responsibilities | Collaborators |
|-----------------|---------------|
| Store the current authenticated User instance in memory | User |
| Provide access to the current User instance | User |
| Clear the current User instance on logout | None |
| Retrieve current user's UID from Firebase Authentication | FirebaseAuth |

### Event

| Responsibilities | Collaborators |
|-----------------|---------------|
| Store unique Firestore event ID | User |
| Store display name of event | None |
| Store event description | None |
| Store date and time of event | None |
| Store event location | None |
| Store organizer's Firestore ID | None |
| Store maximum entrant capacity | None |
| Store registration start and end dates | None |
| Store URI for event poster image | None |
| Maintain list of users on waiting list | User |
| Maintain list of invited users | User |
| Maintain list of all invited users | User |
| Maintain list of confirmed entrants | User |
| Maintain list of declined users | User |
| Track whether location enforcement is required | None |
| Provide getters and setters for all fields | None |

### EventArrayAdapter

| Responsibilities | Collaborators |
|-----------------|---------------|
| Inflate or recycle event item layout for ListView | LayoutInflater |
| Bind Event data to view components | Event |
| Display event name | TextView |
| Display event date in formatted style | TextView |
| Display registration end status with countdown | TextView |
| Display event poster image with placeholder | ImageView, Glide |
| Fetch organizer name asynchronously from Firestore using organizer ID | FirebaseFirestore, User |
| Handle missing or null data gracefully (event name, date, organizer, poster) | None |

### EventCarouselAdapter

| Responsibilities | Collaborators |
|-----------------|---------------|
| Inflate card layout for RecyclerView | LayoutInflater |
| Bind Event data to carousel card views | Event |
| Display event poster image with placeholder | ImageView, Glide |
| Display event name | TextView |
| Display event date | TextView |
| Display event location | TextView |
| Display registration end countdown | TextView |
| Display open/full status based on capacity and entrants | TextView |
| Fetch organizer name asynchronously from Firestore | FirebaseFirestore, User |
| Update adapter dataset with new events | RecyclerView |

### EventHistoryAdapter

| Responsibilities | Collaborators |
|-----------------|---------------|
| Inflate RecyclerView row for event history | LayoutInflater |
| Bind event name and user status to row | Event |
| Determine current user's status (Accepted, Selected, In waitlist, Rejected, Pending Invite) | Event, User |
| Color-code status labels | TextView, Android Color |
| Navigate to EventUserChoice or EventDetailsActivity based on status | Intent, Context, EventUserChoice, EventDetailsActivity |
| Check if user exists in specific event lists | ArrayList<User> |

### NotificationAdapter

| Responsibilities | Collaborators |
|-----------------|---------------|
| Inflate RecyclerView rows for notifications | LayoutInflater |
| Bind notification message based on type | AppNotification |
| Calculate and display relative time (e.g., "Just now", "2 hours ago") | Date, System.currentTimeMillis |
| Toggle unread indicator visibility | View, Android UI |
| Hold references to notification UI components to avoid repeated lookups | ViewHolder, TextView, View |

### NotificationLogAdapter

| Responsibilities | Collaborators |
|-----------------|---------------|
| Inflate ListView rows for raw notification logs | LayoutInflater |
| Bind data from Firestore map to UI components | Map<String, Object> |
| Display event name, type, timestamp, and read/unread status | TextView, com.google.firebase.Timestamp |
| Color-code status dynamically (green for read, red for unread) | Color, Android UI |
| Make rows unclickable to act as read-only display cards | View |

### OrganizerCommentArrayAdapter

| Responsibilities | Collaborators |
|-----------------|---------------|
| Inflate ListView rows for organizer comment management | LayoutInflater |
| Bind comment text, timestamp, username, and profile image | Comment, TextView, ImageView |
| Fetch user info asynchronously from Firestore | FirebaseFirestore |
| Load and display profile images with Glide | Glide |
| Always display delete button with confirmation dialog | ImageButton, AlertDialog |
| Remove comment on deletion and refresh adapter | CommentService, ArrayAdapter methods |

### OrganizerListAdapter

| Responsibilities | Collaborators |
|-----------------|---------------|
| Inflate or recycle ListView rows for organizers | LayoutInflater |
| Display organizer name and profile image | TextView, ImageView |
| Load profile images with Glide and provide placeholder fallback | Glide, default_avatar drawable |
| Show delete button with confirmation dialog | ImageButton, AlertDialog |
| Trigger organizer removal via OrganizerListActivity | OrganizerListActivity, removeOrganizer method |

### User Model Overview

| Field | Type | Description |
|-------|------|-------------|
| `id` | String | Firestore document ID (unique) |
| `name` | String | Full name of the user |
| `email` | String | Email address |
| `phone` | String | Phone number (nullable, defaults to empty string) |
| `description` | String | Optional bio or description |
| `location` | String | Optional location |
| `username` | String | Display username |
| `role` | String | User role: ENTRANT, ORGANIZER, or ADMIN |
| `profileImage` | String | URL to profile image |
| `isOrganizer` | boolean | Flag if the user is an organizer |
| `latitude` | Double | Latitude coordinate (optional) |
| `longitude` | Double | Longitude coordinate (optional) |
| `notificationsEnabled` | boolean | Opt-in for notifications (default true) |

**Notes:**
- Serializable to allow passing between activities.
- `get` methods return safe defaults (e.g., empty strings) if fields are null.
- Role enum `Role { USER, ADMIN }` exists for internal reference.

### UserListAdapter

| Responsibilities | Collaborators |
|-----------------|---------------|
| Display a list of User objects in a ListView | User |
| Load and display user profile images using Glide with a fallback avatar | AdminUserListActivity |
| Show a delete confirmation dialog before removing a user | AdminUserProfileActivity |
| Delegate user deletion to AdminUserListActivity | Glide |
| Navigate to AdminUserProfileActivity on row click in interactive mode | |
| Hide delete button and disable clicks in read-only mode | |

### WaitlistAdapter

| Responsibilities | Collaborators |
|-----------------|---------------|
| Display a list of WaitlistUser objects in a RecyclerView | WaitlistUser |
| Load and display user profile images using Glide with a fallback avatar | OnRemoveClickListener |
| Dispatch remove button click events to OnRemoveClickListener | OnLongClickListener |
| Dispatch long-press events to OnLongClickListener when provided | Glide |
| Bind user name and profile image to each row view | |

### WaitlistUser

| Responsibilities | Collaborators |
|-----------------|---------------|
| Store the Firestore user ID of a waitlisted user | |
| Store the display name of a waitlisted user | |
| Store the profile image of a waitlisted user | |
| Provide read access to userId, name, and profileImage via getters | |

### CommentCallback (interface)

| Responsibilities | Collaborators |
|-----------------|---------------|
| Define a callback contract for receiving a list of Comment objects asynchronously | Comment |

### CommentService

| Responsibilities | Collaborators |
|-----------------|---------------|
| Add a new comment with a timestamp to Firestore | Comment |
| Fetch all comments for a given event from Firestore | CommentCallback |
| Fetch all comments in Firestore for admin use | CurrentUser |
| Delete a comment if the current user is its owner | FirebaseFirestore |
| Delete a comment if the current user is the organizer of the associated event | |
| Delete a comment if the current user is an admin | |
| Delete all comments associated with a given event | |
| Show a Toast for success, failure, or unauthorized delete attempts | |

### ImageService

| Responsibilities | Collaborators |
|-----------------|---------------|
| Upload a profile image to Firebase Storage | FirebaseAuth |
| Save a profile image download URL to the user's Firestore document | FirebaseStorage |
| Upload an event poster image to Firebase Storage | FirebaseFirestore |
| Save an event poster download URL to the event's Firestore document | |
| Show a Toast for success or failure of upload operations | |

### LotteryCallback (interface)

| Responsibilities | Collaborators |
|-----------------|---------------|
| Define a callback contract for receiving the result of a lottery operation asynchronously | |

### LotteryService

| Responsibilities | Collaborators |
|-----------------|---------------|
| Fetch event data from Firestore to run the lottery | Event |
| Calculate remaining capacity based on invited and confirmed users | User |
| Randomly sample users from the waitlist up to remaining capacity | LotteryCallback |
| Update the invited and waiting lists in Firestore after the lottery | NotificationService |
| Trigger lottery result notifications via NotificationService | FirebaseFirestore |
| Return early with a message if the event is full or waitlist is empty | |
| Dispatch lottery outcome via LotteryCallback | |

### NotificationService

| Responsibilities | Collaborators |
|-----------------|---------------|
| Append lottery result notifications to selected and rejected users' Firestore documents | User |
| Append a waitlist joined notification to a user's Firestore document | WaitlistUser |
| Append a private event invite notification to a user's Firestore document | FirebaseFirestore |
| Append a cancelled invitation notification to a user's Firestore document | |
| Append a waitlist update notification to all users on the waitlist | |
| Append a co-organizer invite notification to a user's Firestore document | |
| Check if a user has notifications enabled before writing | |
| Build and write a notification entry map to Firestore | |

### AdminEventListActivity

| Responsibilities | Collaborators |
|-----------------|---------------|
| Display a list of all events fetched from Firestore | Event |
| Fetch all events from the Firestore events collection | EventArrayAdapter |
| Refresh the event list on every resume | FirebaseFirestore |
| Navigate to EventDetailsActivity when an event is clicked | EventDetailsActivity |
| Navigate back to the previous screen on back button click | |


