### 1. EventRepository
**Owner:** Himesh
**Description:** Centralized data access layer for event data.
| Responsibilities | Collaborators |
| :--- | :--- |
| Create new event records in the database (`createEvent()`). | `EventRemoteDataSource` |
| Fetch all events (`getEvents()`). | `Event` (Model) |
| Fetch events filtered by organizer ID (`getEventsByOrganizer()`). | |
| Retrieve a specific event by ID asynchronously (`getEventByIdAsync()`). | |
| Update existing event details (`updateEvent()`). | |
| Delete events from the database (`deleteEvent()`). | |
 
### 2. EventRemoteDataSource
**Owner:** Himesh
**Description:** Handles direct Firestore communication for the events collection.
| Responsibilities | Collaborators |
| :--- | :--- |
| Create a new event document in Firestore (`createEvent()`). | `FirebaseFirestore` |
| Retrieve a specific event document by ID (`getEventById()`). | `Event` (Model) |
| Fetch all event documents (`getAllEvents()`). | |
| Fetch events filtered by organizer ID (`getEventsByOrganizer()`). | |
| Update an existing event document (`updateEvent()`). | |
| Delete an event document (`deleteEvent()`). | |
 
### 3. StorageRepository
**Owner:** Himesh
**Description:** Centralized data access layer for Firebase Storage media files.
| Responsibilities | Collaborators |
| :--- | :--- |
| Upload an event poster image from a local URI (`uploadPoster()`). | `FirebaseStorage` |
| Upload a generated QR code bitmap (`uploadQRCode()`). | |
| Retrieve the download URL for an event poster (`getPosterUrl()`). | |
| Retrieve the download URL for an event QR code (`getQRCodeUrl()`). | |
| Delete a file from Firebase Storage by path (`deleteImage()`). | |
 
### 4. CreateEventViewModel
**Owner:** Himesh
**Description:** Manages UI state and business logic for the event creation process. Poster images are stored as external URLs; no Firebase Storage upload is used.
| Responsibilities | Collaborators |
| :--- | :--- |
| Create a new event document in Firestore via the repository (`createEvent()`). | `EventRepository` |
| Patch the poster image URL into the event document after creation. | `Event` (Model) |
| Expose saving state to disable the Create button during a write. | `FirebaseFirestore` |
| Expose error messages to the fragment via LiveData. | |
| Expose event creation success trigger via LiveData. | |
 
### 5. OrganizerCreateFragment
**Owner:** Himesh
**Description:** UI controller for the event creation screen. Replaces the planned CreateEventFragment.
| Responsibilities | Collaborators |
| :--- | :--- |
| Capture user input for event title, description, and poster URL. | `CreateEventViewModel` |
| Show a date/time picker for setting the registration start and end timestamps. | `UserLocalDataSource` |
| Allow organizer to set optional waitlist and event capacity limits. | `OrganizerToolsFragment` |
| Render a geolocation toggle switch. | |
| Route the create action to the ViewModel for processing. | |
| Navigate back to OrganizerToolsFragment on success or back press. | |
 
### 6. ManageEventViewModel
**Owner:** Himesh
**Description:** Manages UI state and business logic for loading waitlists and running the lottery. Acts as the bridge between the organizer UI and RegistrationRepository's runLottery() method.
| Responsibilities | Collaborators |
| :--- | :--- |
| Load all waitlist entries for a specific event (`loadWaitlist()`). | `RegistrationRepository` |
| Load events created by a specific organizer (`loadOrganizerEvents()`). | `NotificationRepository` |
| Receive the Draw Lottery action from OrganizerManageFragment and call `RegistrationRepository.runLottery()` (`drawLottery()`). | `EventRepository` |
| Fetch event capacity from Firestore, shuffle waitlisted users, pick winners and losers, and update statuses via Firestore batch write. | `FirebaseFirestore` |
| Send win/loss notifications to users after lottery completes via NotificationRepository. | |
| Expose entrant list, event list, error, loading, and lottery-completed states via LiveData. | |
 
### 7. OrganizerManageFragment
**Owner:** Himesh
**Description:** UI controller for the active event management screen. Shows the organizer's own events, then the waitlist for a selected event. This is the UI entry point for the lottery — tapping "Draw Lottery" calls ManageEventViewModel.drawLottery(), which in turn calls RegistrationRepository.runLottery().
| Responsibilities | Collaborators |
| :--- | :--- |
| Display the organizer's event list on load. | `ManageEventViewModel` |
| Allow the organizer to tap an event to view its waitlist. | `EventAdapter` |
| Display the waitlist of the selected event. | `WaitlistAdapter` |
| Trigger the lottery draw via "Draw Lottery" button → calls `ManageEventViewModel.drawLottery()`. | `UserLocalDataSource` |
| Navigate back to OrganizerToolsFragment or to event list mode. | `MainActivity` |
| Display loading and error states from the ViewModel. | |
 
### 8. ManageEventFragment
**Owner:** Himesh
**Description:** UI controller for managing a single event's waitlist, launched directly with an event ID. Focused view of one event's waitlist only.
| Responsibilities | Collaborators |
| :--- | :--- |
| Display the waitlist of a specific event passed via arguments. | `ManageEventViewModel` |
| Trigger lottery draw via "Draw Lottery" button. | `WaitlistAdapter` |
| Show lottery completion feedback via Toast. | |
| Display loading and error states from the ViewModel. | |
 
### 9. EventListFragment
**Owner:** Summayah
**Description:** Event browsing is handled directly in MainActivity using a RecyclerView and EventAdapter. A separate EventListFragment class was not found in the codebase.
| Responsibilities | Collaborators |
| :--- | :--- |
| Absorbed into MainActivity — see MainActivity card. | |
 
### 10. EventDetailsFragment
**Owner:** Summayah
**Description:** Displays detailed information about a selected event and allows users to join or leave the waitlist.
| Responsibilities | Collaborators |
| :--- | :--- |
| Display event title, description, registration window, and waitlist count. | `RegistrationRepository` |
| Allow the user to join the waiting list. | `FirebaseFirestore` |
| Allow the user to leave the waiting list. | `GuestSignUpFragment` |
| Support auto-join flow when launched with `ARG_AUTO_JOIN=true`. | `LotteryGuidelinesFragment` |
| Navigate guests to GuestSignUpFragment instead of joining directly. | `EventQrFragment` |
| Navigate to LotteryGuidelinesFragment and EventQrFragment. | `NavController` |
| Navigate back to home screen or pop the back stack. | |
 
### 11. EventDetailViewModel
**Owner:** Summayah
**Description:** Was planned but not implemented. Event detail logic is handled directly in EventDetailsFragment using FirebaseFirestore and RegistrationRepository inline.
| Responsibilities | Collaborators |
| :--- | :--- |
| Not implemented as a standalone class. | |
 
### 12. Notification
**Owner:** Farhan
**Description:** Plain data class representing a notification entity.
| Responsibilities | Collaborators |
| :--- | :--- |
| Store `userId`, `eventId`, `message`, and `type` fields. | None — plain data class |
| Store `timestamp` (set automatically on construction). | |
| Provide an empty constructor for Firestore deserialization. | |
 
### 13. NotificationRemoteDataSource
**Owner:** Farhan
**Description:** Handles Firestore reads and writes for the notifications collection.
| Responsibilities | Collaborators |
| :--- | :--- |
| Save a single notification to Firestore (`saveNotification()`). | `FirebaseFirestore` |
| Save multiple notifications efficiently using a WriteBatch (`saveNotificationsBatch()`). | `Notification` (Model) |
| Listen for real-time notification updates for a specific user (`listenForNotifications()`). | `NotificationRepository` |
 
### 14. NotificationRepository
**Owner:** Farhan
**Description:** Coordinates notification sending logic for lottery outcomes.
| Responsibilities | Collaborators |
| :--- | :--- |
| Send "selected" notifications to winning entrants (`notifySelected()`). | `NotificationRemoteDataSource` |
| Send "not selected" notifications to losing entrants (`notifyNotSelected()`). | `Notification` (Model) |
| Forward real-time notification listener calls to the data source (`listenForNotifications()`). | |
 
### 15. NotificationViewModel
**Owner:** Farhan
**Description:** Was planned but not implemented as a standalone class. Notification data is accessed directly via NotificationRepository in fragments.
| Responsibilities | Collaborators |
| :--- | :--- |
| Not implemented as a standalone class. | |
 
### 16. NotificationFragment
**Owner:** Farhan
**Description:** Displays a real-time list of notifications for the current user.
| Responsibilities | Collaborators |
| :--- | :--- |
| Display a RecyclerView list of notifications. | `NotificationRepository` |
| Resolve the current user's UUID via UserLocalDataSource. | `NotificationAdapter` |
| Listen for real-time notification updates. | `UserLocalDataSource` |
 
### 17. OrganizerNotifyFragment
**Owner:** Farhan
**Description:** Was planned but not implemented. Organizer notifications are sent automatically by ManageEventViewModel after the lottery draw.
| Responsibilities | Collaborators |
| :--- | :--- |
| Not implemented as a standalone class. | |
 
### 18. AbacusMessagingService
**Owner:** Farhan
**Description:** Planned FCM service class. Not implemented in the codebase.
| Responsibilities | Collaborators |
| :--- | :--- |
| Not implemented. | |
 
### 19. AdminLogsFragment
**Owner:** Farhan / Erika
**Description:** Admin-only screen with two tabs: Images and Profiles. Replaces the planned AAdminNotifyFragment.
| Responsibilities | Collaborators |
| :--- | :--- |
| Display tabbed UI with Images and Profiles tabs via ViewPager2. | `AdminViewModel` |
| Load and display all event poster images in the Images tab. | `AdminImageAdapter` |
| Load and display all user profiles in the Profiles tab. | `AdminProfileAdapter` |
| Show a confirmation dialog before deleting an image or profile. | `TabLayout` |
| Delegate delete actions to AdminViewModel on confirmation. | |
| Show empty state when a tab has no content. | |
 
### 20. MainQrScanFragment
**Owner:** Erika
**Description:** Provides a live camera QR code scanner. Replaces the planned QRScanFragment.
| Responsibilities | Collaborators |
| :--- | :--- |
| Display the camera viewfinder for scanning QR codes. | `MainActivity` |
| Request camera permission at runtime. | `EventDetailsFragment` |
| Decode scanned QR codes using ZXing DecoratedBarcodeView. | `ZXing` |
| Extract the event ID from a successful scan result. | |
| Navigate to EventDetailsFragment on a valid scan. | |
| Pause and resume the scanner with the fragment lifecycle. | |
 
### 21. EventQrFragment
**Owner:** Erika
**Description:** Displays the QR code for a specific event, accessible from EventDetailsFragment.
| Responsibilities | Collaborators |
| :--- | :--- |
| Accept event ID and event name as fragment arguments. | `QRCodeGenerator` |
| Generate a QR code bitmap from the event ID using QRCodeGenerator. | `NavController` |
| Display the event name, event ID, and QR code image. | |
| Navigate back to the previous screen. | |
 
### 22. AdminBrowseFragment
**Owner:** Erika
**Description:** Planned class replaced by AdminLogsFragment in the final implementation.
| Responsibilities | Collaborators |
| :--- | :--- |
| Replaced by AdminLogsFragment. | |
 
### 23. AdminViewModel
**Owner:** Erika
**Description:** ViewModel for admin moderation of images and profiles.
| Responsibilities | Collaborators |
| :--- | :--- |
| Load all events with poster images for moderation (`loadImages()`). | `FirebaseFirestore` |
| Load all user profiles for moderation (`loadProfiles()`). | `Event` (Model) |
| Soft-delete a user profile by setting `isDeleted = true` (`deleteProfile()`). | `User` (Model) |
| Delete a poster image URL from an event document (`deleteImage()`). | |
| Expose images list, profiles list, and error state via LiveData. | |
 
### 24. SplashActivity
**Owner:** Dyna
**Description:** Entry point of the app. Shows an animated logo, checks user state, and routes accordingly.
| Responsibilities | Collaborators |
| :--- | :--- |
| Show an animated splash logo on launch. | `UserRepository` |
| Check if a UUID exists on the device. | `LoginActivity` |
| Auto-navigate returning logged-in users to MainActivity. | `MainActivity` |
| Auto-navigate previous guest sessions to MainActivity as guest. | |
| Show "Get Started" and "Browse as Guest" buttons for brand new devices. | |
| Route "Get Started" to LoginActivity and "Browse as Guest" to MainActivity. | |
 
### 25. UserRepository
**Owner:** Dyna
**Description:** Single source of truth for all user identity and profile data. Coordinates between UserLocalDataSource and UserRemoteDataSource.
| Responsibilities | Collaborators |
| :--- | :--- |
| Generate a UUID on first launch and persist it locally (`getOrCreateUUID()`). | `UserLocalDataSource` |
| Initialize user identity and ensure a Firestore document exists (`initializeUserAsync()`). | `UserRemoteDataSource` |
| Sign the device in anonymously via Firebase Auth if not already signed in. | `FirebaseAuth` |
| Get the current user ID asynchronously (`getCurrentUserIdAsync()`). | |
| Load user profile from Firestore (`getProfileAsync()`). | |
| Save profile fields to Firestore using merge (`saveProfileAsync()`). | |
| Soft-delete the user profile and hard-delete their waitlist entries (`deleteProfileAsync()`). | |
| Delete the Firebase Auth account on profile deletion. | |
| Clear local UUID and sign out of Firebase Auth (`clearLocalSession()`). | |
 
### 26. UserLocalDataSource
**Owner:** Dyna
**Description:** The only class that directly reads and writes the device UUID, using SharedPreferences.
| Responsibilities | Collaborators |
| :--- | :--- |
| Read the UUID from SharedPreferences synchronously (`getUUIDSync()` / `getDeviceId()`). | `SharedPreferences` |
| Write the UUID to SharedPreferences (`saveUUIDSync()` / `saveDeviceId()`). | `Android Context` |
| Clear the stored UUID on logout (`clearDeviceId()`). | |
| Return null if no UUID has been saved yet. | |
 
### 27. UserRemoteDataSource
**Owner:** Dyna
**Description:** The only class that directly touches the Firestore users/ collection.
| Responsibilities | Collaborators |
| :--- | :--- |
| Create a new user document in Firestore (`createUserSync()`). | `FirebaseFirestore` |
| Read and deserialize a user document by UUID (`getUserSync()`). | `User` (Model) |
| Merge updated fields into an existing user document (`updateUserSync()`). | |
| Soft-delete a user document by setting `isDeleted = true` and `deletedAt` (`deleteUserSync()`). | |
| Hard-delete all registrations documents for a user (`deleteWaitlistEntriesForUser()`). | |
 
### 28. ProfileViewModel
**Owner:** Dyna
**Description:** Holds all business logic and state for the profile screen. Sits between ProfileFragment and UserRepository.
| Responsibilities | Collaborators |
| :--- | :--- |
| Hold form field state (name, email, phone, role, notificationsEnabled) across rotations. | `UserRepository` |
| Validate the name field (must not be empty). | `LiveData` |
| Validate the email field (must contain @ and .). | |
| Call `saveProfileAsync()` on the repository when inputs are valid. | |
| Call `loadProfile()` on the repository when the screen opens. | |
| Call `deleteProfileAsync()` on the repository after user confirms. | |
| Handle logout by clearing local session and resetting state. | |
| Expose error messages, saving state, guest state, toast messages, and deletion trigger via LiveData. | |
 
### 29. ProfileFragment
**Owner:** Dyna
**Description:** The profile screen UI. Observes LiveData from ProfileViewModel. Contains no business logic or data access.
| Responsibilities | Collaborators |
| :--- | :--- |
| Display name, email, and phone input fields. | `ProfileViewModel` |
| Show a guest banner with a "Link Account" button when in guest mode. | `AlertDialog` |
| Show full editable profile UI for logged-in users. | `LoginActivity` |
| Observe LiveData from ViewModel and update UI accordingly. | |
| Show a confirmation dialog when Save, Delete, or Logout is tapped. | |
| Clear all fields and show guest state after profile deletion. | |
| Navigate back to home screen. | |
 
### 30. RegistrationHistoryFragment
**Owner:** Dyna
**Description:** Displays a scrollable list of the current user's past event registrations. Supports both authenticated users and guests.
| Responsibilities | Collaborators |
| :--- | :--- |
| Display a RecyclerView list of past registrations with event title, status badge, and poster image. | `RegistrationHistoryViewModel` |
| Show empty state view if no registrations exist. | `RegistrationRemoteDataSource` |
| Support swipe-to-refresh to reload registration data. | `EventDetailsFragment` |
| Show a progress bar while loading. | `NavController` |
| Navigate to EventDetailsFragment when a registration item is tapped. | |
| Support guest users by querying by stored guest email. | |
 
### 31. RegistrationHistoryViewModel
**Owner:** Dyna
**Description:** Fetches and holds the current user's registration history. Maps raw status strings to human-readable labels.
| Responsibilities | Collaborators |
| :--- | :--- |
| Fetch registration history via the RegistrationRepository interface on load. | `RegistrationRepository` (interface) |
| Skip fetch if data is already loaded; force re-fetch on refresh. | `LiveData` |
| Map status strings to display labels (waitlisted → "On Waitlist", invited/selected → "Selected!", accepted → "Enrolled", declined → "Declined", cancelled → "Cancelled"). | |
| Hold the registration list and loading/error state in LiveData. | |
 
### 32. User
**Owner:** Dyna
**Description:** Plain data class representing a user document in Firestore.
| Responsibilities | Collaborators |
| :--- | :--- |
| Store identity fields (`uid` / `deviceId`). | None — plain data class |
| Store profile fields (`name`, `email`, `phone`). | |
| Store timestamps (`createdAt` as String, `lastLoginAt` as long, `deletedAt` as long). | |
| Store status flags (`isGuest`, `isDeleted`, `notificationsEnabled`). | |
| Store `role` (entrant / organizer / admin) and `status` (winner / loser). | |
| Use `@PropertyName("isGuest")` to ensure correct Firestore field naming. | |
| Provide an empty constructor for Firestore deserialization. | |
 
### 33. RegistrationRepository
**Owner:** Kaylee
**Description:** Manages all waitlist and lottery actions. Joins registration data with user data for display.
| Responsibilities | Collaborators |
| :--- | :--- |
| Add an entrant to the waitlist (`joinWaitlist()`). | `RegistrationRemoteDataSource` |
| Remove an entrant from the waitlist (`leaveWaitlist()`). | `UserRemoteDataSource` |
| Run the lottery selection algorithm to invite waitlisted users (`runLottery()`). | `FirebaseFirestore` |
| Invite the next waitlisted user as a replacement (`drawReplacement()`). | |
| Accept an invitation (`acceptInvitation()`). | |
| Decline an invitation (`declineInvitation()`). | |
| Cancel an entrant (`cancelEntrant()`). | |
| Invite a specific entrant (`inviteEntrant()`). | |
| Check if a user is on a waitlist (`isOnWaitlist()`). | |
| Get a single user's waitlist entry (`getUserEntry()`). | |
| Get all entries for an event (`getAllEntries()`). | |
| Get waitlisted-only entries for an event (`getWaitlisted()`). | |
| Get the registration history for a user (`getHistoryForUser()`). | |
| Get the waitlist size for an event (`getWaitListSize()`). | |
 
### 34. RegistrationRemoteDataSource
**Owner:** Kaylee
**Description:** Performs CRUD operations on the registrations collection in Firestore. Supports both authenticated users and guests.
| Responsibilities | Collaborators |
| :--- | :--- |
| Check if a user is on a waitlist (`isUserOnWaitlistSync()`). | `FirebaseFirestore` |
| Get a single user's waitlist entry (`getUserWaitlistEntry()`). | `WaitlistEntry` (Model) |
| Get the size of an event's waitlist (`getWaitlistSizeSync()`). | |
| Join a waitlist (`joinWaitlistSync()`). | |
| Remove a waitlist entry (`removeWaitlistEntrySync()`). | |
| Update a user's waitlist entry status (`updateUserEntryStatusSync()`). | |
| Get all entries for an event (`getEntriesSync()`). | |
| Get entries with a specific status (`getEntriesWithStatusSync()`). | |
| Get registration history for an authenticated user (`getHistoryForUserSync()`). | |
| Get registration history for a guest user by email (`getHistoryForGuestSync()`). | |
 
### 35. WaitlistViewFragment
**Owner:** Kaylee / Himesh
**Description:** Fragment for organizers to view the full waitlist of a specific event. Launched with an event ID and title via fragment arguments.
| Responsibilities | Collaborators |
| :--- | :--- |
| Display the event title and total entrant count. | `RegistrationRepository` |
| Load all waitlist entries for the given event on view creation. | `WaitlistAdapter` |
| Display the waitlist in a RecyclerView. | |
| Show a Toast on failed waitlist load. | |
 
### 36. WaitlistEntry
**Owner:** Kaylee
**Description:** Entity class representing a single waitlist entry in the registrations Firestore collection.
| Responsibilities | Collaborators |
| :--- | :--- |
| Store Firestore fields: `userId`, `eventId`, `status`, `lotteryNumber`, `timestamp`. | None — plain data class |
| Store transient display fields `userName` and `userEmail` (excluded from Firestore, populated at runtime). | |
| Provide status constants: `STATUS_WAITLISTED`, `STATUS_INVITED`, `STATUS_ACCEPTED`, `STATUS_DECLINED`, `STATUS_CANCELLED`. | |
| Implement `Comparable<WaitlistEntry>` to sort entries by lottery number ascending. | |
| Provide compatibility getters `getUserID()` and `getEventID()` for older code. | |
| Provide an empty constructor for Firestore deserialization. | |
 
### 37. Event
**Owner:** Himesh
**Description:** Plain data class representing an event document in Firestore.
| Responsibilities | Collaborators |
| :--- | :--- |
| Store event identity fields (`eventId`). | None — plain data class |
| Store event details (`title`, `description`, `organizerId`). | |
| Store registration window (`registrationStart`, `registrationEnd`). | |
| Store capacity and settings (`waitlistCapacity`, `eventCapacity`, `waitlistCount`, `geoRequired`). | |
| Store media URLs (`posterImageUrl`, `qrCodeUrl`). | |
| Provide an empty constructor for Firestore deserialization. | |
 
### 37b. Registration
**Owner:** Kaylee
**Description:** Plain data class representing a registration/waitlist entry for a user in an event, including its lottery status.
| Responsibilities | Collaborators |
| :--- | :--- |
| Store registration identity fields (`registrationId`, `eventId`, `userId`). | None — plain data class |
| Store registration status (`waitlisted` / `invited` / `accepted` / `declined` / `cancelled`). | |
| Store timestamps (`joinedAt`, `updatedAt`) and optional lottery metadata (`lotteryNumber`). | |
| Provide an empty constructor for Firestore deserialization. | |
| Map to and from Firestore document format. | |
 
### 38. RegisterActivity
**Owner:** Dyna
**Description:** Handles new user registration with Firebase Auth and saves profile to Firestore.
| Responsibilities | Collaborators |
| :--- | :--- |
| Validate name, email, and password inputs. | `FirebaseAuth` |
| Create a new Firebase Auth account. | `UserRepository` |
| Save the new user's profile to Firestore after Auth creation. | `LoginActivity` |
| Navigate to MainActivity on successful registration. | `MainActivity` |
 
--- 
### N1. MainActivity
**Owner:** Summayah
**Description:** The single Activity that hosts all fragments via the Navigation component. Also handles event browsing, filtering, and bottom navigation.
| Responsibilities | Collaborators |
| :--- | :--- |
| Host all fragments via NavController and NavHostFragment. | `EventRepository` |
| Display the event browse list in a RecyclerView on the home screen. | `UserRepository` |
| Apply keyword and date filters to the event list. | `EventAdapter` |
| Resolve the current user's key (UUID or guest email) for join-status checks. | `UserLocalDataSource` |
| Detect user role from Firestore and show/hide organizer and admin tools. | `NavController` |
| Manage bottom navigation bar visibility. | `BottomNavigationView` |
| Route navigation between home, profile, QR scan, inbox, and organizer/admin screens. | |
 
### N2. LoginActivity
**Owner:** Dyna
**Description:** Handles user login with Firebase Auth.
| Responsibilities | Collaborators |
| :--- | :--- |
| Authenticate user with email and password via Firebase Auth. | `FirebaseAuth` |
| Restore the existing Firestore UUID after login to preserve user history. | `UserRepository` |
| Sync display name between Firebase Auth and Firestore profile. | `UserLocalDataSource` |
| Handle password reset email sending. | `RegisterActivity` |
| Navigate to MainActivity on successful login with role. | `MainActivity` |
| Navigate to RegisterActivity via sign-up link. | |
 
### N3. GuestSignUpFragment
**Owner:** Summayah
**Description:** Allows a guest user to join an event waitlist by providing a name and email without creating an account.
| Responsibilities | Collaborators |
| :--- | :--- |
| Capture guest name and email inputs with validation. | `FirebaseFirestore` |
| Check for duplicate guest registration before writing. | `EventDetailsFragment` |
| Check waitlist capacity before writing. | `RegisterActivity` |
| Write guest registration to registrations/ and event waitlist/ subcollection. | `NavController` |
| Persist guest email to SharedPreferences for duplicate detection. | |
| Pre-fill email from SharedPreferences if available. | |
| Navigate to RegisterActivity via "Create account?" link. | |
 
### N4. LotteryGuidelinesFragment
**Owner:** Summayah
**Description:** Displays the lottery selection guidelines for a specific event, loaded from Firestore with fallback defaults.
| Responsibilities | Collaborators |
| :--- | :--- |
| Accept an event ID as a fragment argument. | `FirebaseFirestore` |
| Load event data from Firestore to populate guideline fields. | `Event` (Model) |
| Display selection process, entrant count, draw date, and eligibility text. | `NavController` |
| Fall back to default guideline text when no event data is available. | |
| Navigate back via back button. | |
 
### N5. MainInboxFragment
**Owner:** Farhan / Summayah
**Description:** Inbox screen that displays real-time notifications for the current user. Functionally equivalent to NotificationFragment.
| Responsibilities | Collaborators |
| :--- | :--- |
| Display a RecyclerView list of notifications. | `NotificationRepository` |
| Resolve the current user's UUID via UserLocalDataSource. | `NotificationAdapter` |
| Listen for real-time notification updates. | `UserLocalDataSource` |
 
### N6. OrganizerToolsFragment
**Owner:** Himesh
**Description:** Landing page for organizer and admin tools.
| Responsibilities | Collaborators |
| :--- | :--- |
| Display "Create Event" and "My Events" buttons. | `MainActivity` |
| Navigate to OrganizerCreateFragment on "Create Event". | |
| Navigate to OrganizerManageFragment on "My Events". | |
 
### N7. OrganizerLogsFragment
**Owner:** Himesh
**Description:** Stub fragment to show logs of waitlist activity, lottery draws, and notifications sent. To be implemented.
| Responsibilities | Collaborators |
| :--- | :--- |
| Stub — to be implemented. | |
 
### N8. MainSavedFragment
**Owner:** Summayah
**Description:** Stub fragment for the saved events screen. To be implemented.
| Responsibilities | Collaborators |
| :--- | :--- |
| Stub — to be implemented. | |
 
### N9. MainQrScanFragment
**Owner:** Erika
**Description:** Provides a live camera QR code scanner. Replaces the planned QRScanFragment.
| Responsibilities | Collaborators |
| :--- | :--- |
| Display the camera viewfinder for scanning QR codes. | `MainActivity` |
| Request camera permission at runtime. | `EventDetailsFragment` |
| Decode scanned QR codes using ZXing DecoratedBarcodeView. | `ZXing` |
| Extract the event ID from a successful scan result. | |
| Navigate to EventDetailsFragment on a valid scan. | |
| Pause and resume the scanner with the fragment lifecycle. | |
 
### N10. QRCodeGenerator
**Owner:** Erika
**Description:** Utility class responsible for generating QR code bitmaps for events. Called by EventQrFragment to produce the scannable code that encodes an event ID.
| Responsibilities | Collaborators |
| :--- | :--- |
| Generate a square QR code bitmap from a content string and size (`generateQRCode()`). | `ZXing` (`QRCodeWriter`, `BitMatrix`) |
| Apply high error correction (level H) and UTF-8 encoding hints. | |
| Convert the ZXing BitMatrix output into an Android Bitmap. | |
| Return null if content is empty or generation fails. | |
 
### N15. AbacusApplication
**Owner:** Dyna
**Description:** Application class for initializing global components on app start.
| Responsibilities | Collaborators |
| :--- | :--- |
| Initialize Firebase Firestore with offline persistence enabled. | `FirebaseFirestore` |
| Initialize the global UserRepository instance. | `UserRepository` |
| Check and log current Firebase Auth state on startup. | `FirebaseAuth` |
| Expose the global UserRepository to callers (`getUserRepository()`). | `UserLocalDataSource` |
 

 