# Team Hub

Alliance pick lists, a build season tracker and a drive practice log for FRC teams.

- **Events:** tap Setup and paste a free read key from https://www.thebluealliance.com/account. The key stays on your device.
- **Sharing:** tap Setup and enter the same 6-digit team code you use in Scout Ratings.

## Firebase rules

Live sharing uses the Scout Ratings Firebase project. In the Firebase console, open Firestore Database, then Rules. Keep everything already there and add this block just inside `match /databases/{database}/documents {`, then tap Publish:

```
match /teams/{code}/{list}/{id} {
  allow read, write: if request.auth != null
    && code.matches('^[0-9]{6}$')
    && list in ['hubpicks', 'hubtasks', 'hubparts', 'hubruns', 'hubmeta'];
}
```

Anyone who has the team code can see and change that team's lists.
