# Firestore Architecture

### Schema

The following is our current organization of data in our Firestore database, including all collections, documents, and fields.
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
				- eventID:
				- ...
			> ...
                 > comments (subcollection)
			> comnment1 (doc)
				- userID:
				- timestamp:
				- content:
			> comment2 (doc)
				- userID:
				- ...
			> ...

	> eventID1 (doc)
		- description:
		- ...
		> waitlist (subcollection)
			> waitlistEntry1 (doc)
				- eventID:
				- ...
			> ...
	> ...
```