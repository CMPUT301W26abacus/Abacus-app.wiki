# Firestore Architecture

**Schema**
```
> users (collection)
	> userID1 (doc)
		- createdAt:
		- email:
		- isGuest:
		- lastLoginAt:
		- name:
		- notificationsEnabled:
		- phone:
		- role:
		- uid:
	> userID2 (doc)
		- createdAt:
		- ...
	> ...
> events (collection)
	> eventID1 (doc)
		- description:
		- eventId:
		- geoRequired:
		- organizerId:
		- posterImageUrl:
		- qrCodeUrl:
		- registrationEnd:
		- registrationStart:
		- title:
		- waitlistCapacity:
		> waitlist (subcollection)
			> waitlistEntry1 (doc)
				- eventID:
				- joinTime:
				- lotteryNumber:
				- status:
				- userID:
			> waitlistEntry2 (doc)
				- userID:
				- ...
			> ...
	> eventID2 (doc)
		- description:
		- ...
			> waitlist (subcollection)
				> waitlistEntry1
					- userID:
					- ...
				> ...
	- ...
```