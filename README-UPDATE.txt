OUR LITTLE WORLD — UPDATE

Included:
- index.html (replace the existing index.html in the GitHub repository)
- Interactive 3D photo carousel: drag to rotate, faster/normal speed, pause, tap a photo to enlarge.
- Music now plays from the beginning of song.mp3 (no forced 17.2-second seek).
- Message wall appears on the same page and syncs live through Firebase.

IMPORTANT FIREBASE SETUP (one-time):
1. Open Firebase Console for project: our-little-world-fb7c9
2. Authentication -> Sign-in method -> enable Anonymous.
3. Firestore Database -> Rules -> publish the rules below.

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /messages/{messageId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null
        && request.resource.data.keys().hasOnly(['name', 'message', 'createdAt'])
        && request.resource.data.name is string
        && request.resource.data.name.size() <= 35
        && request.resource.data.message is string
        && request.resource.data.message.size() > 0
        && request.resource.data.message.size() <= 500
        && request.resource.data.createdAt == request.time;
      allow update, delete: if false;
    }
  }
}

Privacy note:
Messages are visible to anyone who can open the website link. This is intentional per the requested shared message wall. Do not post private or sensitive information.

The site still expects these existing files in the repository root:
photo1.jpg, photo2.jpg, photo3.jpg, photo4.jpg, photo5.jpg, song.mp3
