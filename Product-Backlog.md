<html>
<body>
<!--StartFragment--><html><head></head><body><p>This page will contain all the user stories along with their story points and risk levels. TODO: Edit the risk levels and story points according to what you believe they are.</p>
<p><strong>Risk level</strong></p>
<ul>
<li><strong>Low</strong>: Small change. Limited scope. Low chance of major rework.</li>
<li><strong>Medium</strong>: Some complexity or dependencies. Moderate chance of rework.</li>
<li><strong>High</strong>: Complex feature, new/unknown tech, or many dependencies. High chance of rework or blockers.</li>
</ul>
<p><strong>Story points</strong> (relative effort)</p>
<ul>
<li><strong>1</strong>: Tiny. Straightforward. A few small edits.</li>
<li><strong>2</strong>: Small. One clear task.</li>
<li><strong>3</strong>: Medium. A few steps and some testing.</li>
<li><strong>5</strong>: Large. Multiple components or tricky edge cases.</li>
<li><strong>8</strong>: Very large. Needs breakdown into smaller stories.</li>
<li><strong>13</strong>: Too large. Must be split before implementation.</li>
</ul>

User Role | User Story Code | User Story Description | Risk Level | Story Points | Half-way Checkpoint Release
-- | -- | -- | -- | -- | --
Entrant | US 01.01.01 | As an entrant, I want to join the waiting list for a specific event | Medium | 5 | Yes
Entrant | US 01.01.02 | As an entrant, I want to leave the waiting list for a specific event | Medium | 3 | Yes
Entrant | US 01.01.03 | As an entrant, I want to be able to see a list of events that I can join the waiting list for. | High | 8 | Yes
Entrant | US 01.01.04 | As an entrant, I want to filter events based on my interests and availability. | High | 8 | Yes
Entrant | US 01.02.01 | As an entrant, I want to provide my personal information such as name, email and optional phone number in the app | Medium | 3 | Yes
Entrant | US 01.02.02 | As an entrant I want to update information such as name, email and contact information on my profile | Low | 2 | Yes
Entrant | US 01.02.03 | As an entrant, I want to have a history of events I have registered for, whether I was selected or not. | Medium | 3 | Yes
Entrant | US 01.02.04 | As an entrant, I want to delete my profile if I no longer wish to use the app. | Medium | 3 | No
Entrant | US 01.04.01 | As an entrant I want to receive notification when I am chosen to participate from the waiting list (when I "win" the lottery) | Medium | 5 | Yes
Entrant | US 01.04.02 | As an entrant I want to receive notification of when I am not chosen on the app (when I "lose" the lottery) | Low | 3 | Yes
Entrant | US 01.04.03 | As an entrant I want to opt out of receiving notifications from organizers and admins | Low | 2 | Yes
Entrant | US 01.05.01 | As an entrant I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up. | Low | 3 | No
Entrant | US 01.05.02 | As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event. | Low | 2 | Yes
Entrant | US 01.05.03 | As an entrant I want to be able to decline an invitation when chosen to participate in an event. | Low | 2 | Yes
Entrant | US 01.05.04 | As an entrant, I want to know how many total entrants are on the waiting list for an event. | Low | 1 | Yes
Entrant | US 01.05.05 | As an entrant, I want to be informed about the criteria or guidelines for the lottery selection process. | Low | 2 | Yes
Entrant | US 01.06.01 | As an entrant I want to view event details within the app by scanning the promotional QR code. | Medium | 3 | Yes
Entrant | US 01.06.02 | As an entrant I want to be able to be sign up for an event by from the event details. | Low | 2 | Yes
Entrant | US 01.07.01 | As an entrant, I want to be identified by my device, so that I don't have to use a username and password. | Medium | 5 | Yes
Organizer | US 02.01.01 | As an organizer I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app. | High | 8 | Yes
Organizer | US 02.01.04 | As an organizer, I want to set a registration period. | Low | 2 | Yes
Organizer | US 02.02.01 | As an organizer I want to view the list of entrants who joined my event waiting list | Low | 3 | Yes
Organizer | US 02.02.02 | As an organizer I want to see on a map where entrants joined my event waiting list from. | High | 5 | No
Organizer | US 02.02.03 | As an organizer I want to enable or disable the geolocation requirement for my event. | Low | 1 | Yes
Organizer | US 02.03.01 | As an organizer I want to OPTIONALLY limit the number of entrants who can join my waiting list. | Low | 2 | Yes
Organizer | US 02.04.01 | As an organizer I want to upload an event poster to the event details page to provide visual information to entrants. | Medium | 5 | Yes
Organizer | US 02.04.02 | As an organizer I want to update an event poster to provide visual information to entrants. | Low | 2 | No
Organizer | US 02.05.01 | As an organizer I want to send a notification to chosen entrants to sign up for events. | Medium | 5 | Yes
Organizer | US 02.05.02 | As an organizer I want to set the system to sample a specified number of attendees to register for the event. | Medium | 3 | Yes
Organizer | US 02.05.03 | As an organizer I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation. | Medium | 3 | No
Organizer | US 02.06.01 | As an organizer I want to view a list of all chosen entrants who are invited to apply. | Low | 2 | No
Organizer | US 02.06.02 | As an organizer I want to see a list of all the cancelled entrants. | Low | 2 | No
Organizer | US 02.06.03 | As an organizer I want to see a final list of entrants who enrolled for the event. | Low | 2 | No
Organizer | US 02.06.04 | As an organizer I want to cancel entrants that did not sign up for the event | Medium | 3 | No
Organizer | US 02.06.05 | As an organizer I want to export a final list of entrants who enrolled for the event in CSV format. | Medium | 5 | No
Organizer | US 02.07.01 | As an organizer I want to send notifications to all entrants on the waiting list | Low | 2 | No
Organizer | US 02.07.02 | As an organizer I want to send notifications to all selected entrants | Low | 2 | No
Organizer | US 02.07.03 | As an organizer I want to send a notification to all cancelled entrants | Low | 2 | No
Admin | US 03.01.01 | As an administrator, I want to be able to remove events. | low | 1 | Yes
Admin | US 03.02.01 | As an administrator, I want to be able to remove profiles. | low | 1 | No
Admin | US 03.03.01 | As an administrator, I want to be able to remove images. | low | 1 | No
Admin | US 03.04.01 | As an administrator, I want to be able to browse events. | low | 1 | Yes
Admin | US 03.05.01 | As an administrator, I want to be able to browse profiles. | medium | 5 | No
Admin | US 03.06.01 | As an administrator, I want to be able to browse images that are uploaded so I can remove them if necessary. | medium | 5 | No
Admin | US 03.07.01 | As an administrator I want to remove organizers that violate app policy. | low | 1 | No
Admin | US 03.08.01 | As an administrator, I want to review logs of all notifications sent to entrants by organizers. | High | 8 | No
Entrant | US 01.05.06 | As an entrant, I want to receive a notification that I've been invited to join the waiting list for a private event. | NA | NA | No
Entrant | US 01.05.07 | As an entrant, I want to accept or decline an invitation to join the waiting list for a private event. | NA | NA | No
Entrant | US 01.08.01 | As an entrant, I want to post a comment on an event. | NA | NA | No
Entrant | US 01.08.02 | As an entrant, I want to view comments on an event. | NA | NA | No
Entrant | US 01.09.01 | As an entrant, I want to receive a notification if I have been invited to be a co-organizer for an event. | NA | NA | No
Organizer | US 02.01.01 | As an organizer I want to create a new public event and generate a unique promotional QR code that links to the event description and event poster in the app. | NA | NA | No
Organizer | US 02.01.02 | As an organizer, I want to create a private event that is not visible on the event listing and does not generate a promotional QR code. | NA | NA | No
Organizer | US 02.01.03 | As an organizer, I want to invite specific entrants to a private event's waiting list by searching via name, phone number and/or email. | NA | NA | No
Organizer | US 02.08.01 | As an organizer, I want to view and delete entrant comments on my event. | NA | NA | No
Organizer | US 02.08.02 | As an organizer, I want to comment on my events. | NA | NA | No
Organizer | US 02.09.01 | As an organizer, I want to assign an entrant as a co-organizer for my event, which prevents them from joining the entrant pool for that event. | NA | NA | No
Admin | US 03.09.01 | As an administrator, I should also be able to be an organizer and/or an entrant with my admin profile. | NA | NA | No
Admin | US 03.10.01 | As an administrator, I want to remove event comments that violate app policy. | NA | NA | No

</body></html><!--EndFragment-->
</body>
</html>This page will contain all the user stories along with their story points and risk levels. TODO: Edit the risk levels and story points according to what you believe they are.

**Risk level**

- **Low**: Small change. Limited scope. Low chance of major rework.
- **Medium**: Some complexity or dependencies. Moderate chance of rework.
- **High**: Complex feature, new/unknown tech, or many dependencies. High chance of rework or blockers.

**Story points** (relative effort)

- **1**: Tiny. Straightforward. A few small edits.
- **2**: Small. One clear task.
- **3**: Medium. A few steps and some testing.
- **5**: Large. Multiple components or tricky edge cases.
- **8**: Very large. Needs breakdown into smaller stories.
- **13**: Too large. Must be split before implementation.


| User Role | User Story Code | User Story Description | Risk Level | Story Points | Half-way Checkpoint Release |
|-----------|----------------|------------------------|------------|--------------|--------------------|
| Entrant | [[US 01.01.01](https://github.com/CMPUT301W26abacus/Abacus/issues/56)](https://github.com/CMPUT301W26abacus/Abacus/issues/56) | As an entrant, I want to join the waiting list for a specific event | Medium | 5 | Yes |
| Entrant | [[US 01.01.02](https://github.com/CMPUT301W26abacus/Abacus/issues/12)](https://github.com/CMPUT301W26abacus/Abacus/issues/12) | As an entrant, I want to leave the waiting list for a specific event | Medium | 3 | Yes |
| Entrant | [[US 01.01.03](https://github.com/CMPUT301W26abacus/Abacus/issues/13)](https://github.com/CMPUT301W26abacus/Abacus/issues/13) | As an entrant, I want to be able to see a list of events that I can join the waiting list for. | High | 8 | Yes |
| Entrant | [[US 01.01.04](https://github.com/CMPUT301W26abacus/Abacus/issues/14)](https://github.com/CMPUT301W26abacus/Abacus/issues/14) | As an entrant, I want to filter events based on my interests and availability. | High | 8 | Yes |
| Entrant | [[US 01.02.01](https://github.com/CMPUT301W26abacus/Abacus/issues/15)](https://github.com/CMPUT301W26abacus/Abacus/issues/15) | As an entrant, I want to provide my personal information such as name, email and optional phone number in the app | Medium | 3 | Yes |
| Entrant | [[US 01.02.02](https://github.com/CMPUT301W26abacus/Abacus/issues/16)](https://github.com/CMPUT301W26abacus/Abacus/issues/16) | As an entrant I want to update information such as name, email and contact information on my profile | Low | 2 | Yes |
| Entrant | [[US 01.02.03](https://github.com/CMPUT301W26abacus/Abacus/issues/17)](https://github.com/CMPUT301W26abacus/Abacus/issues/17) | As an entrant, I want to have a history of events I have registered for, whether I was selected or not. | Medium | 3 | Yes |
| Entrant | [[US 01.02.04](https://github.com/CMPUT301W26abacus/Abacus/issues/18)](https://github.com/CMPUT301W26abacus/Abacus/issues/18) | As an entrant, I want to delete my profile if I no longer wish to use the app. | Medium | 3 | No |
| Entrant | [[US 01.04.01](https://github.com/CMPUT301W26abacus/Abacus/issues/19)](https://github.com/CMPUT301W26abacus/Abacus/issues/19) | As an entrant I want to receive notification when I am chosen to participate from the waiting list (when I "win" the lottery) | Medium | 5 | Yes |
| Entrant | [[US 01.04.02](https://github.com/CMPUT301W26abacus/Abacus/issues/20)](https://github.com/CMPUT301W26abacus/Abacus/issues/20) | As an entrant I want to receive notification of when I am not chosen on the app (when I "lose" the lottery) | Low | 3 | Yes |
| Entrant | [[US 01.04.03](https://github.com/CMPUT301W26abacus/Abacus/issues/21)](https://github.com/CMPUT301W26abacus/Abacus/issues/21) | As an entrant I want to opt out of receiving notifications from organizers and admins | Low | 2 | Yes |
| Entrant | [[US 01.05.01](https://github.com/CMPUT301W26abacus/Abacus/issues/22)](https://github.com/CMPUT301W26abacus/Abacus/issues/22) | As an entrant I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up. | Low | 3 | No |
| Entrant | [[US 01.05.02](https://github.com/CMPUT301W26abacus/Abacus/issues/23)](https://github.com/CMPUT301W26abacus/Abacus/issues/23) | As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event. | Low | 2 | Yes |
| Entrant | [[US 01.05.03](https://github.com/CMPUT301W26abacus/Abacus/issues/24)](https://github.com/CMPUT301W26abacus/Abacus/issues/24) | As an entrant I want to be able to decline an invitation when chosen to participate in an event. | Low | 2 | Yes |
| Entrant | [[US 01.05.04](https://github.com/CMPUT301W26abacus/Abacus/issues/25)](https://github.com/CMPUT301W26abacus/Abacus/issues/25) | As an entrant, I want to know how many total entrants are on the waiting list for an event. | Low | 1 | Yes |
| Entrant | [[US 01.05.05](https://github.com/CMPUT301W26abacus/Abacus/issues/26)](https://github.com/CMPUT301W26abacus/Abacus/issues/26) | As an entrant, I want to be informed about the criteria or guidelines for the lottery selection process. | Low | 2 | Yes |
| Entrant | [[US 01.06.01](https://github.com/CMPUT301W26abacus/Abacus/issues/27)](https://github.com/CMPUT301W26abacus/Abacus/issues/27) | As an entrant I want to view event details within the app by scanning the promotional QR code. | Medium | 3 | Yes |
| Entrant | [[US 01.06.02](https://github.com/CMPUT301W26abacus/Abacus/issues/28)](https://github.com/CMPUT301W26abacus/Abacus/issues/28) | As an entrant I want to be able to be sign up for an event by from the event details. | Low | 2 | Yes |
| Entrant | [[US 01.07.01](https://github.com/CMPUT301W26abacus/Abacus/issues/29)](https://github.com/CMPUT301W26abacus/Abacus/issues/29) | As an entrant, I want to be identified by my device, so that I don't have to use a username and password. | Medium | 5 | Yes |
| Organizer | [[US 02.01.01](https://github.com/CMPUT301W26abacus/Abacus/issues/30)](https://github.com/CMPUT301W26abacus/Abacus/issues/30) | As an organizer I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app. | High | 8 | Yes |
| Organizer | [[US 02.01.04](https://github.com/CMPUT301W26abacus/Abacus/issues/31)](https://github.com/CMPUT301W26abacus/Abacus/issues/31) | As an organizer, I want to set a registration period. | Low | 2 | Yes |
| Organizer | [[US 02.02.01](https://github.com/CMPUT301W26abacus/Abacus/issues/32)](https://github.com/CMPUT301W26abacus/Abacus/issues/32) | As an organizer I want to view the list of entrants who joined my event waiting list | Low | 3 | Yes |
| Organizer | [[US 02.02.02](https://github.com/CMPUT301W26abacus/Abacus/issues/33)](https://github.com/CMPUT301W26abacus/Abacus/issues/33) | As an organizer I want to see on a map where entrants joined my event waiting list from. | High | 5 | No |
| Organizer | [[US 02.02.03](https://github.com/CMPUT301W26abacus/Abacus/issues/34)](https://github.com/CMPUT301W26abacus/Abacus/issues/34) | As an organizer I want to enable or disable the geolocation requirement for my event. | Low | 1 | Yes |
| Organizer | [[US 02.03.01](https://github.com/CMPUT301W26abacus/Abacus/issues/35)](https://github.com/CMPUT301W26abacus/Abacus/issues/35) | As an organizer I want to OPTIONALLY limit the number of entrants who can join my waiting list. | Low | 2 | Yes |
| Organizer | [[US 02.04.01](https://github.com/CMPUT301W26abacus/Abacus/issues/36)](https://github.com/CMPUT301W26abacus/Abacus/issues/36) | As an organizer I want to upload an event poster to the event details page to provide visual information to entrants. | Medium | 5 | Yes |
| Organizer | [[US 02.04.02](https://github.com/CMPUT301W26abacus/Abacus/issues/37)](https://github.com/CMPUT301W26abacus/Abacus/issues/37) | As an organizer I want to update an event poster to provide visual information to entrants. | Low | 2 | No |
| Organizer | [[US 02.05.01](https://github.com/CMPUT301W26abacus/Abacus/issues/38)](https://github.com/CMPUT301W26abacus/Abacus/issues/38) | As an organizer I want to send a notification to chosen entrants to sign up for events. | Medium | 5 | Yes |
| Organizer | [[US 02.05.02](https://github.com/CMPUT301W26abacus/Abacus/issues/39)](https://github.com/CMPUT301W26abacus/Abacus/issues/39) | As an organizer I want to set the system to sample a specified number of attendees to register for the event. | Medium | 3 | Yes |
| Organizer | [[US 02.05.03](https://github.com/CMPUT301W26abacus/Abacus/issues/40)](https://github.com/CMPUT301W26abacus/Abacus/issues/40) | As an organizer I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation. | Medium | 3 | No |
| Organizer | [[US 02.06.01](https://github.com/CMPUT301W26abacus/Abacus/issues/41)](https://github.com/CMPUT301W26abacus/Abacus/issues/41) | As an organizer I want to view a list of all chosen entrants who are invited to apply. | Low | 2 | No |
| Organizer | [[US 02.06.02](https://github.com/CMPUT301W26abacus/Abacus/issues/42)](https://github.com/CMPUT301W26abacus/Abacus/issues/42) | As an organizer I want to see a list of all the cancelled entrants. | Low | 2 | No |
| Organizer | [[US 02.06.03](https://github.com/CMPUT301W26abacus/Abacus/issues/43)](https://github.com/CMPUT301W26abacus/Abacus/issues/43) | As an organizer I want to see a final list of entrants who enrolled for the event. | Low | 2 | No |
| Organizer | [[US 02.06.04](https://github.com/CMPUT301W26abacus/Abacus/issues/44)](https://github.com/CMPUT301W26abacus/Abacus/issues/44) | As an organizer I want to cancel entrants that did not sign up for the event | Medium | 3 | No |
| Organizer | [[US 02.06.05](https://github.com/CMPUT301W26abacus/Abacus/issues/45)](https://github.com/CMPUT301W26abacus/Abacus/issues/45) | As an organizer I want to export a final list of entrants who enrolled for the event in CSV format. | Medium | 5 | No |
| Organizer | [[US 02.07.01](https://github.com/CMPUT301W26abacus/Abacus/issues/46)](https://github.com/CMPUT301W26abacus/Abacus/issues/46) | As an organizer I want to send notifications to all entrants on the waiting list | Low | 2 | No |
| Organizer | [[US 02.07.02](https://github.com/CMPUT301W26abacus/Abacus/issues/47)](https://github.com/CMPUT301W26abacus/Abacus/issues/47) | As an organizer I want to send notifications to all selected entrants | Low | 2 | No |
| Organizer | [[US 02.07.03](https://github.com/CMPUT301W26abacus/Abacus/issues/58)](https://github.com/CMPUT301W26abacus/Abacus/issues/58) | As an organizer I want to send a notification to all cancelled entrants | Low | 2 | No |
| Admin | [[US 03.01.01](https://github.com/CMPUT301W26abacus/Abacus/issues/48)](https://github.com/CMPUT301W26abacus/Abacus/issues/48) | As an administrator, I want to be able to remove events. | low | 1 | Yes |
| Admin | [[US 03.02.01](https://github.com/CMPUT301W26abacus/Abacus/issues/49)](https://github.com/CMPUT301W26abacus/Abacus/issues/49) | As an administrator, I want to be able to remove profiles. | low | 1 | No |
| Admin | [[US 03.03.01](https://github.com/CMPUT301W26abacus/Abacus/issues/50)](https://github.com/CMPUT301W26abacus/Abacus/issues/50) | As an administrator, I want to be able to remove images. | low | 1 | No |
| Admin | [[US 03.04.01](https://github.com/CMPUT301W26abacus/Abacus/issues/52)](https://github.com/CMPUT301W26abacus/Abacus/issues/52) | As an administrator, I want to be able to browse events. | low | 1 | Yes |
| Admin | [[US 03.05.01](https://github.com/CMPUT301W26abacus/Abacus/issues/53)](https://github.com/CMPUT301W26abacus/Abacus/issues/53) | As an administrator, I want to be able to browse profiles. | medium | 5 | No |
| Admin | [[US 03.06.01](https://github.com/CMPUT301W26abacus/Abacus/issues/54)](https://github.com/CMPUT301W26abacus/Abacus/issues/54) | As an administrator, I want to be able to browse images that are uploaded so I can remove them if necessary. | medium | 5 | No |
| Admin | [[US 03.07.01](https://github.com/CMPUT301W26abacus/Abacus/issues/57)](https://github.com/CMPUT301W26abacus/Abacus/issues/57) | As an administrator I want to remove organizers that violate app policy. | low | 1 | No |
| Admin | [[US 03.08.01](https://github.com/CMPUT301W26abacus/Abacus/issues/55)](https://github.com/CMPUT301W26abacus/Abacus/issues/55) | As an administrator, I want to review logs of all notifications sent to entrants by organizers. | High | 8 | No |
| Entrant | US 01.05.06 | As an entrant, I want to receive a notification that I've been invited to join the waiting list for a private event. | NA | NA | No |
| Entrant | US 01.05.07 | As an entrant, I want to accept or decline an invitation to join the waiting list for a private event. | NA | NA | No |
| Entrant | US 01.08.01 | As an entrant, I want to post a comment on an event. | NA | NA | No |
| Entrant | US 01.08.02 | As an entrant, I want to view comments on an event. | NA | NA | No |
| Entrant | US 01.09.01 | As an entrant, I want to receive a notification if I have been invited to be a co-organizer for an event. | NA | NA | No |
| Organizer | US 02.01.01 | As an organizer I want to create a new public event and generate a unique promotional QR code that links to the event description and event poster in the app. | NA | NA | No |
| Organizer | US 02.01.02 | As an organizer, I want to create a private event that is not visible on the event listing and does not generate a promotional QR code. | NA | NA | No |
| Organizer | US 02.01.03 | As an organizer, I want to invite specific entrants to a private event's waiting list by searching via name, phone number and/or email. | NA | NA | No |
| Organizer | US 02.08.01 | As an organizer, I want to view and delete entrant comments on my event. | NA | NA | No |
| Organizer | US 02.08.02 | As an organizer, I want to comment on my events. | NA | NA | No |
| Organizer | US 02.09.01 | As an organizer, I want to assign an entrant as a co-organizer for my event, which prevents them from joining the entrant pool for that event. | NA | NA | No |
| Admin | US 03.09.01 | As an administrator, I should also be able to be an organizer and/or an entrant with my admin profile. | NA | NA | No |
| Admin | US 03.10.01 | As an administrator, I want to remove event comments that violate app policy. | NA | NA | No |