## Meeting Minutes 1 - February 11, 2026


Source Notes: [Meeting Document](https://docs.google.com/document/d/1WGjsZe2KguVAGqHlJ7faNe5xyxT59uwjAwOSfvqiPp4/edit?usp=sharing_)

Reference Note: [Additional Reference](https://docs.google.com/document/d/1fxzcmrgaY28_E733KrseqE0KynJoLxZa/edit_)

### Agenda
Missing Details / Bugs

(Items marked with green highlight indicate completed tasks)
**Profile**
* Need loading page between profile and main page when device role changes for pages and navigations to refresh
* Necessary for logging out/deleting
* Also needed for admin mode switching
* Profile page back button sometimes broken
* When signing up, allow user to select between being an organizer or entrant
* Need to handle devices associated with multiple accounts

### Entrant
**Home**
Join button occasionally not working
Filter events based on interests (consider event 
UI needs fixing for filter 
Date filtering should be inclusive of in-between 
Item list needs 
Saved functionality is non-existent

**Events**
* Join waitlist button is not constrained 
* Joined button should display status similarly to history ("waitlisted", "rejected", etc.) — consider consulting existing history code for 
* When selected, show "accept/decline" 
* Change sign-in flow for guests upon accepting invitation (not when 
* When event is full, button should not be clickable and display "Event 
* Not currently displaying waitlist count — no way to know actual event 
* Comments need to be implemented

**Notifications**
* Not displaying message when selected
* Should allow user to navigate back to event details to accept/decline
* Background is hardcoded and should be dynamic
* Need opt-out option
* Notification when invited to co-organize
* Currently when selected, entrant is automatically "accepted" — instead, event details should update with accept/decline buttons in place of "join waitlist"

**History**
Button should allow user to navigate to event details — could reuse existing join button code on MainActivity
Co-organizer option must be added
When user is a co-organizer for a specific event, "join" should change to "edit" (similar to organizer functionality)
Allow mode switching to access manage event and invite options (but cannot invite other co-organizers)

### Organizer
* Create Event
* Create new navigation icon for create event page (ic_create — plus sign or pencil icon)
* Remove "tools" page
* Event capacity is still not a mandatory field
* Discuss with Summayah: add at least one mandatory interest flag
* Consider allowing image insertion from phone and storing on external website (not Firebase)
* Add public/private options — private events should not generate QR code
* Waitlist capacity should not be larger than event capacity
* Add registration period — events currently stay even after they've ended

**Manage Events**
* Create new navigation icon for managing events (consider reusing tool cog icon)
* When viewing list of entrants, allow filtering by: invited, cancelled, waitlisted, etc.
* Add page to browse entrant profiles
* Add another navigation bar icon (magnifying glass/search)
* Could reuse admin "logs" profile code
* Instead of "delete" button, implement "invite" functionality
* Must be able to search by name, phone number, and/or email
* Actions for selected entrants:
* Invite specific entrants to a private event's waiting list
* Invite as co-organizer

**Home**
* Instead of "join," button should show "edit" — on press, opens event details in editable mode

**Event Details**
* Add geolocation functionality — add button in event details for organizer to view map
* Instead of "join," button should be "edit" — allow poster changes
* Consider limiting certain changes based on permissions
* Organizers can comment on and delete comments from their own events only

### Admin
* Deleting functionality is severely broken (except for image deletion)

### Logs
* Allow filtering profiles based on role
* Add mode switching option in profile page
* Can delete comments on all events (not just owned)

### Notifications
* Must be notified of all invitations from organizers to entrants

*Erika comprehensive list of bugs as of March 19, 2026