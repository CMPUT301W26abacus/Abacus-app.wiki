
### 1. EventRepository
**Owner:** Himesh

**Description:** Centralized data access layer for event data.

| Responsibilities | Collaborators |
| :--- | :--- |
| Create new event records in the database (`createEvent()`). | `EventRemoteDataSource` |
| Fetch lists of events (`getEvents()`). | `Event` (Model) |
| Retrieve specific event details by ID (`getEventById()`). | |
| Update existing event details (`updateEvent()`). | |
| Delete events from the database (`deleteEvent()`). | |

### 2. EventRemoteDataSource
**Owner:** Himesh

**Description:** Handles direct network communication with Firebase Firestore for events.

| Responsibilities | Collaborators |
| :--- | :--- |
| Execute Firestore API calls to write data to the `events/` collection. | Firebase Firestore |
| Execute Firestore API calls to fetch, update, and delete event documents. | `Event` (Model) |

### 3. StorageRepository
**Owner:** Himesh

**Description:** Centralized data access layer for Firebase Storage media files.

| Responsibilities | Collaborators |
| :--- | :--- |
| Upload new event poster images to storage (`uploadPoster()`). | Firebase Storage |
| Update existing event poster images (`updatePoster()`). | `Event` (Model) |
| Upload generated promotional QR codes (`uploadQRCode()`). | |
| Retrieve all associated images for display (`getAllImages()`). | |
| Delete images when events or posters are removed (`deleteImage()`). | |

### 4. CreateEventViewModel
**Owner:** Himesh

**Description:** Manages UI state and business logic for the event creation process. 

| Responsibilities | Collaborators |
| :--- | :--- |
| Process input to set an event's registration period (US 02.01.04). | `EventRepository` |
| Process input to set an optional capacity limit for entrants (US 02.03.01). | `StorageRepository` |
| Process image data to upload a new event poster (US 02.04.01). | `Event` (Model) |
| Process image data to update an existing event poster (US 02.04.02). | |
| Process user input to enable or disable the geolocation requirement (US 02.02.03). | |

### 5. CreateEventFragment
**Owner:** Himesh

**Description:** UI Controller for the event creation screen.

| Responsibilities | Collaborators |
| :--- | :--- |
| Capture user input for event details, registration periods, and capacity limits. | `CreateEventViewModel` |
| Display an image picker UI for uploading or updating posters. | |
| Render the toggle switch for enabling/disabling the geolocation requirement. | |
| Route user actions to the `CreateEventViewModel` for processing. | |

### 6. ManageEventViewModel
**Owner:** Himesh

**Description:** Manages UI state and business logic for tracking entrants and finalizing the lottery.

| Responsibilities | Collaborators |
| :--- | :--- |
| Fetch the list of entrants who joined the waiting list (US 02.02.01). | `EventRepository` |
| Aggregate geolocation data to show where entrants joined from (US 02.02.02). | `RegistrationRepository` |
| Fetch lists of chosen entrants (US 02.06.01), cancelled entrants (US 02.06.02), and final enrolled entrants (US 02.06.03). | `Event` (Model) |
| Execute the manual cancellation of entrants who did not sign up (US 02.06.04). | `User` (Model) |
| Format the final list of enrolled entrants and export it to a CSV file (US 02.06.05). | |

### 7. OrganizerManageFragment
**Owner:** Himesh  
**Description:** UI Controller for the active event management screen.
 
| Responsibilities | Collaborators |
| :--- | :--- |
| Display the organizer's event list on load. | `ManageEventViewModel` |
| Allow organizer to select an event to view its waitlist. | `EventAdapter` |
| Display the waitlist of a selected event. | `WaitlistAdapter` |
| Trigger lottery draw via "Draw Lottery" button. | `UserLocalDataSource` |
| Show lottery completion feedback via Toast. | `MainActivity` |
| Navigate back to OrganizerToolsFragment. | |
| Display loading and error states from the ViewModel. | |

### 8. EventListFragment
**Owner:** Summayah

**Description:** UI controller responsible for displaying and managing the list of available events for entrants.

| Responsibilities | Collaborators |
| :--- | :--- |
| Show a list of available events to the user. | `EventListViewModel` |
| Allow users to browse or filter events. | RecyclerView Adapter (`item_event.xml`) |
| Open the Event Detail screen when an event is selected. | `NavController` |
| Receive event data from the ViewModel. | `EventRepository` |
| Display event data in `fragment_event_list.xml`. | |

### 9. EventListViewModel
**Owner:** Summayah

**Description:** Manages and prepares event list data for the EventListFragment UI.

| Responsibilities | Collaborators |
| :--- | :--- |
| Retrieve list of events from repository. | `EventRepository` |
| Provide LiveData of events to UI layer. | `EventListFragment` |
| Handle filtering for event display. | `EventRemoteDataSource` |
| Maintain UI-related data across configuration changes. | |

### 10. EventDetailsFragment
**Owner:** Summayah

**Description:** Displays detailed information about a selected event and allows users to manage their waitlist status.

| Responsibilities | Collaborators |
| :--- | :--- |
| Show detailed event information. | `EventDetailViewModel` |
| Show registration window and availability. | |
| Allow the user to join the waiting list. | `RegistrationRepository` |
| Allow the user to leave the waiting list. | |
| Receive updates from the ViewModel. | `EventRepository` |
| Display data in `fragment_event_detail.xml`. | `NavController` |

### 11. EventDetailViewModel
**Owner:** Summayah

**Description:** Handles event details and waitlist actions for the EventDetailFragment.

| Responsibilities | Collaborators |
| :--- | :--- |
| Get detailed event data from the repository. | `EventRepository` |
| Manage joining the waiting list. | `RegistrationRepository` |
| Manage leaving the waiting list. | |
| Update the user’s waitlist status. | `EventDetailFragment` |
| Send updated data to the UI using LiveData. | |
| Keep event data during screen changes. | |

### 12. Notification
**Owner:** Farhan

**Description:** Represents a notification data object containing message details, recipient information, event reference, timestamp, and read status.

| Responsibilities | Collaborators |
| :--- | :--- |
| Store notification ID, recipient ID, and event ID. | |
| Store message content and notification type. | |
| Store timestamp and read/unread status. | |
| Map Firestore documents to Java objects. | |
| Represent a single notification entity in the system. | |

### 13. NotificationRemoteDataSource
**Owner:** Farhan

**Description:** Handles remote storage and retrieval of notifications.

Responsibilities | Collaborators
-- | --
Save notification records to the notifications collection. | FirebaseFirestore
Retrieve notifications for a specific user. | FirebaseFirestore
Retrieve notification logs for admin. | FirebaseFirestore
Return remote data results to the repository. | NotificationRepository

### 14. NotificationRepository
**Owner:** Farhan

**Description:** Coordinates notification logic and recipient segmentation.
| Responsibilities | Collaborators |
| :--- | :--- |
| Send notifications to chosen entrants. | `RegistrationRepository` |
| Send notifications to waiting list entrants. | |
| Send notifications to selected entrants. | |
| Send notifications to cancelled entrants. | |
| Retrieve notification logs. | `NotificationRemoteDataSource` |
| Check user notification preferences before sending. | `UserRepository` |
| Provide notification data to the ViewModel. | `NotificationViewModel` |

### 15. NotificationViewModel
**Owner:** Farhan

**Description:** Handles notification data for the UI and communicates with the repository to fetch and send notifications.

| Responsibilities | Collaborators |
| :--- | :--- |
| Retrieve notifications from the repository. | `NotificationRepository` |
| Trigger notification sending actions. | |
| Expose notification list data to the UI. | `NotificationListFragment` |
| Handle notification preference updates. | `UserRepository` |
| Maintain UI state for organizer broadcast screen. | `OrganizerNotifyFragment` |

### 16. NotificationListFragment
**Owner:** Farhan

**Description:** Displays the list of notifications and handles user interactions within the notification screen.

| Responsibilities | Collaborators |
| :--- | :--- |
| Display the list of notifications. | `NotificationViewModel` |
| Observe notification data changes. | |
| Handle user interaction when tapping a notification. | |
| Navigate to related event details. | |

### 17. OrganizerNotifyFragment
**Owner:** Farhan

**Description:** Provides the UI for organizers to compose and send notifications to specific groups of entrants.

| Responsibilities | Collaborators |
| :--- | :--- |
| Capture organizer input for broadcast messages. | `NotificationViewModel` |
| Allow organizer to select target group. | |
| Display status feedback after sending. | |
| Trigger notification sending action. | |

### 18. AbacusMessagingService
**Owner:** Farhan

**Description:** Receives Firebase Cloud Messaging push notifications and displays them at the system level.

| Responsibilities | Collaborators |
| :--- | :--- |
| Receive push notifications. | |
| Display win/loss alerts to the user. | |
| Forward notification data when tapped. | `NotificationRepository` |

### 19. AAdminNotifyFragment
**Owner:** Farhan

**Description:** Displays notification logs for admin review.

| Responsibilities | Collaborators |
| :--- | :--- |
| Display notification log entries. | `NotificationViewModel` |
| Observe filtered log data from the ViewModel. | |
| Present audit information for review. | |


### 20. QRScanFragment
**Owner:** Erika

**Description:** UI controller for the QR code scanning screen, accessed via a scan button on the main page.

| Responsibilities | Collaborators |
| :--- | :--- |
| Display camera viewfinder UI for scanning QR codes (US 01.06.01). | `QRScanViewModel` |
| Trigger the QR scan library (ZXing / ML Kit) to decode a scanned code. | ZXing / ML Kit |
| Pass scanned QR data to the ViewModel for resolution. | `NavController` |
| Navigate to the Event Detail screen on a successful scan. | |
| Display an error message for invalid or expired QR codes. | |

---

### 21. QRScanViewModel
**Owner:** Erika

**Description:** Manages business logic for resolving scanned QR codes into event destinations.

| Responsibilities | Collaborators |
| :--- | :--- |
| Receive raw QR code data and extract the encoded event ID or deep link. | `EventRepository` |
| Validate that the scanned code corresponds to an existing, active event. | `QRScanFragment` |
| Fetch event details by ID to confirm the event is accessible. | `Event` (Model) |
| Handle invalid or expired code states and expose error to the UI. | |
| Expose the resolved event ID to the Fragment for navigation. | |

---

### 22. AdminBrowseFragment
**Owner:** Erika

**Description:** UI controller for the admin browsing screen, allowing administrators to view and manage events, profiles, and images.

| Responsibilities | Collaborators |
| :--- | :--- |
| Display a list of all events with title, date/time, location, and optional poster (US 03.04.01). | `AdminViewModel` |
| Display a list of all user profiles including name, email, and event history (US 03.05.01). | `NavController` |
| Display a list of all uploaded images with event name, organizer, and date posted (US 03.06.01). | RecyclerView Adapter |
| Provide a filter UI to switch between viewing organizers and participants (US 03.05.01). | |
| Show a confirmation dialog fragment before executing remove actions on events (US 03.01.01), profiles (US 03.02.01, 03.07.01), and images (US 03.03.01). | |
| Delegate remove actions to the ViewModel upon confirmation. | |
| Navigate to Event Detail screen when an admin taps an event (US 03.04.01). | |

---

### 23. AdminViewModel
**Owner:** Erika

**Description:** Manages data fetching and admin action logic for the AdminBrowseFragment.

| Responsibilities | Collaborators |
| :--- | :--- |
| Fetch all events for admin browsing (US 03.04.01). | `EventRepository` |
| Fetch all user profiles for admin browsing (US 03.05.01). | `UserRepository` |
| Fetch all uploaded images for admin moderation (US 03.06.01). | `StorageRepository` |
| Execute event deletion on admin confirmation (US 03.01.01). | `RegistrationRepository` |
| Execute profile deletion for entrants and organizers on admin confirmation (US 03.02.01, 03.07.01). | `AdminBrowseFragment` |
| Execute image deletion on admin confirmation (US 03.03.01). | |
| Expose filtered lists (events, profiles, images) as LiveData to the UI. | |


### 24. SplashActivity
**Owner:** Dyna

****Description:**** Entry point of the app. Silently initializes device identity and routes the user to the correct screen based on their profile status.

Responsibilities | Collaborators
-- | --
Trigger user initialization on app start. | `UserRepository`
Check if a profile exists in Firestore after identity is loaded. | `MainActivity`
Route to profile setup screen if new user. |  
Route to home screen if returning user. |  


****Ref:**** US 01.07.01</p>

### 25. UserRepository
****Owner:**** Dyna

****Description****: Single source of truth for all user identity and profile data. The only class in the app that coordinates between local storage, Firebase Auth, and Firestore for user-related operations.


Responsibilities | Collaborators
-- | --
Generate a UUID on first launch (initializeUser()). | UserLocalDataSource
Retrieve existing UUID on subsequent launches. | UserRemoteDataSource
Sign the device in anonymously via Firebase Auth. | FirebaseAuth
Save profile info to Firestore (saveProfile()). | FirebaseFirestore
Load profile info from Firestore (getProfile()). | FirebaseFirestore
Soft delete the user profile document (deleteProfile()). | FirebaseFirestore
Return the current user ID to any caller (getCurrentUserId()). | FirebaseAuth



****Ref:**** US 01.07.01, US 01.02.01–04

### 26: UserLocalDataSource

****Owner:**** Dyna

****Description:**** The only class that directly reads and writes to DataStore. Responsible exclusively for persisting the device UUID locally on the device.


Responsibilities | Collaborators
-- | --
Read the UUID from DataStore (`getDeviceId()`). | `DataStore`
Write the UUID to DataStore (`saveDeviceId()`). | `Android Context`
Return null if no UUID has been saved yet. |  

****Ref:**** US 01.07.01

### 27. UserRemoteDataSource

****Owner:**** Dyna

****Description:**** The only class that directly touches the Firestore users/ collection. All Firestore reads and writes for user documents go through here.

Responsibilities | Collaborators
-- | --
Create a new user document in Firestore (createUser()). | FirebaseFirestore
Read a user document by deviceId (getUser()). | FirebaseFirestore
Merge updated fields into an existing user document (updateUser()). | FirebaseFirestore
Soft delete a user document by setting deletedAt timestamp (deleteUser()). | FirebaseFirestore 

Ref: US 01.02.01–04

### 28. ProfileViewModel
****Owner:**** Dyna

Description: Holds all business logic and state for the profile screen. Sits between ProfileFragment and UserRepository so the fragment never touches data directly.

Responsibilities | Collaborators
-- | --
Hold form field state across screen rotations. | `UserRepository`
Validate the name field — must not be empty. | `LiveData`
Validate the email field — must contain @ and .. |  
Call `saveProfile()` on the repository when inputs are valid. |  
Call `loadProfile()` on the repository when the screen opens. |  
Call `deleteProfile()` on the repository after user confirms. |  
Expose error messages to the fragment via LiveData. |  
Expose saving state to disable the Save button during a write. |  

****Ref:**** US 01.02.01–04

### 29. ProfileFragment
Owner: Dyna

Description: The profile screen UI. Displays input fields and observes `LiveData` from `ProfileViewModel`. Contains no business logic or data access of its own.

Responsibilities | Collaborators
-- | --
Display name, email, and phone input fields. | `ProfileViewModel`
Observe LiveData from ViewModel and update UI accordingly. | `AlertDialog`
Call `loadProfile()` on screen open via `onViewCreated()`. |  
Call `saveProfile()` when the Save button is tapped. |  
Show a confirmation dialog when Delete Profile is tapped. |  
Clear all fields and show empty state after deletion. |  

****Ref:**** US 01.02.01–04

### 30. RegistrationHistoryFragment
Owner: Dyna
Description: Displays a scrollable list of the current user's past event registrations and their lottery outcomes. Shows an empty state when no registrations exist.

Responsibilities | Collaborators
-- | --
Display a RecyclerView list of past registrations. | `RegistrationHistoryViewModel`
Show event title and status badge per list item. | `RegistrationAdapter`
Show an empty state view if no registrations exist. |  
Observe list LiveData from ViewModel and refresh RecyclerView. |  

Ref: US 01.02.03

### 31. RegistrationHistoryViewModel
****Owner:**** Dyna

****Description:**** Fetches and holds the current user's registration history from Firestore. Maps raw status strings to human-readable display labels before exposing them to the fragment.<

Responsibilities | Collaborators
-- | --
Call getHistoryForUser() on load to fetch registrations. | `RegistrationRepository`
Hold the registration list in LiveData for the fragment to observe. | `LiveData`
Map status strings to display labels (waitlisted → "On Waitlist", selected → "Selected!", accepted → "Enrolled", declined → "Declined", cancelled → "Cancelled"). |  

****Ref:**** US 01.02.03

### 32. User (Data Model)
Owner:  Dyna

Description:Plain data class representing a user document in Firestore. No logic — only holds fields and maps to and from Firestore documents. Required empty constructor is included for Firestore deserialization.
Responsibilities | Collaborators
-- | --
Hold deviceId field. | None — plain data class
Hold name, email, and phone fields. |  
Hold createdAt and deletedAt timestamps. |  
Hold notificationsEnabled boolean flag. |  
Hold role field (entrant, organizer, admin). |  
Provide an empty constructor for Firestore deserialization. |  
Map to and from Firestore document format. |  

Ref: US 01.07.01, US 01.02.01–04


### 33. RegistrationRepository
**Owner:** Kaylee

**Description:** Manages the registration and waitlist status of entrants for all events.

**Organizer UI → runLottery() path (clear call chain)**
- `ManageEventFragment` (Organizer Tools screen)
    - user taps **Run Lottery / Draw Winners**
    - calls `ManageEventViewModel.runLottery(eventId, numWinners)`
- `ManageEventViewModel`
    - validates inputs + permissions (organizer/admin)
    - calls `RegistrationRepository.runLottery(eventId, numWinners)`
- `RegistrationRepository`
    - fetches current waitlist entries for the event
    - runs selection logic + updates statuses in Firestore
    - returns results (winners + remaining waitlist) back to ViewModel
- `ManageEventFragment`
    - displays results + triggers notifications (via `NotificationRepository`, if needed)

| Responsibilities | Collaborators |
| :--- | :--- |
| Add an entrant to the waitlist of the event (`joinWaitlist()`). | `RegistrationRemoteDataSource` |
| Remove an entrant from the waitlist of the event (`leaveWaitlist()`). | `RegistrationHistoryViewModel` |
| Run the random selection algorithm to choose which waitlisted users recieve invites (`runLottery()`). | `AdminViewModel` |
| Invite one new random waitlisted entrant when an invitation is declined (`drawReplacement()`). | `NotificationRepository` |
| Update the status when a user accepts an invitation (`acceptInvitation()`). | `EventDetailViewModel` |
| Update the status when a user declines an invitation (`declineInvitation()`).  | `EventDetailFragment` |
| Remove an entrant that did not sign up for the event (`cancelEntrant()`). | |
| Provide a list of all users currently waitlisted (`getWaitlist()`). | |
| Retrive the registration history of a user (`getHistoryForUser()`).  | |

### 34. RegistrationRemoteDataSource
**Owner:** Kaylee

**Description:** Handles fetching and updating of registration data from the Firestore database.

| Responsibilities | Collaborators |
| :--- | :--- |
| Fetch Registration data from remote database. | `RegistrationRepository` |
| Update Registration data in remote database. | |
| Create Registration records in remote database. | |
| Provide Registration data to collaborating classes. | |

### 35. WaitlistFragment
**Owner:** Kaylee

**Description:** Provides the user interface with functionality of joining/leaving a waitlist.

| Responsibilities | Collaborators |
| :--- | :--- |
| Allows an event organizer to view a list of entrants who joined the waitlist. | `WaitlistViewModel` |
| Allows and organizer to cancel a entrant who did not sign up. | `EventDetailFragment` |
| Allows an organizer to view who is invited to sign up. | `ManageEventFragment` |

### 36. WaitlistEntry (Model)
**Owner:** Kaylee

**Description:** Holds the data pertaining to the entries on the waitlist of an event.

| Responsibilities | Collaborators |
| :--- | :--- |
| Store the entry of a single user on the waitlist of an event. | `WaitlistFragment` |
| Store the random lottery number of an entrant that determines their result in the lottery. | `RegistrationRepository` |
| Store the current status of a waitlist entrant. | |

### 37. Event
**Owner:** Himesh

**Description:** Plain data class representing an event document in Firestore. Holds event fields used across entrant, organizer, and admin flows.

Responsibilities | Collaborators
-- | --
Store event identity fields (eventId). | None — plain data class
Store event details (title, description, posterUrl, location). |  
Store registration window (registrationOpen, registrationClose). |  
Store capacity + settings (capacity, geolocationRequired, waitlistLimit). |  
Store organizer reference (organizerId) and timestamps (createdAt, updatedAt). |  
Provide empty constructor for Firestore deserialization. |  
Map to and from Firestore document format. |

Ref: US 02.01.01, US 01.01.01–04

### 38. RegisterActivity
**Owner:** Dagman
**Description:** Plain data class representing a registration/waitlist entry for a user in an event (and its lottery status)

Responsibilities | Collaborators
-- | --
Store registration identity fields (registrationId, eventId, userId). | None — plain data class
Store registration status (waitlisted/selected/accepted/declined/cancelled). |  
Store timestamps (joinedAt, updatedAt) and optional lottery metadata (lotteryNumber). |  
Provide empty constructor for Firestore deserialization. |  
Map to and from Firestore document format. |  

Ref: US 01.01.01–02, US 01.05.01–04