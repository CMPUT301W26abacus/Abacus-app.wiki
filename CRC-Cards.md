Add your CRC cards here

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

### 7. ManageEventFragment
**Owner:** Himesh

**Description:** UI Controller for the active event management screen.

| Responsibilities | Collaborators |
| :--- | :--- |
| Display lists of waiting, chosen, cancelled, and enrolled entrants. | `ManageEventViewModel` |
| Display a map UI plotting where entrants joined from. | |
| Handle UI clicks for cancelling entrants. | |
| Handle UI clicks to trigger the CSV export. | |

### 8. EventListFragment
**Owner:** Summayah

**Description:** UI controller responsible for displaying and managing the list of available events for entrants.

| Responsibilities | Collaborators |
| :--- | :--- |
| Display list of available events to entrants. | `EventListViewModel` |
| Allow users to browse and filter available events. | RecyclerView Adapter (`item_event.xml`) |
| Navigate to Event Detail screen upon event selection. | `NavController` |
| Observe event data updates from ViewModel. | `EventRepository` |
| Bind event data to UI components in `fragment_event_list.xml`. | |

