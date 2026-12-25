# Budget sync trial

A small test page: can two phones share pretend entries through Google Drive, with no server?
Each phone writes its own file and can only read the other person's file.

## 1. Google Cloud (once, on a computer)

At https://console.cloud.google.com, signed in with a personal Google account:

1. Create a project. Note its **project number** (on the project's dashboard).
2. In APIs & Services > Library, enable **Google Drive API** and **Google Picker API**.
3. In Google Auth Platform, set up the app: audience **External**, and leave it in **Testing**. Add both Google emails as **test users**.
4. Under Data Access, add only the scope `.../auth/drive.file`.
5. Under Clients, create a **Web application** client. Authorized JavaScript origin: the site address only, with no path, for example `https://hadex-pearl.github.io`. Copy the **client ID**. The client secret is not needed: never paste it anywhere.
6. Under APIs & Services > Credentials, create an **API key**. Restrict it to the Google Picker API, and to the websites `https://hadex-pearl.github.io/*` and `https://docs.google.com/*`.

In Testing, Google asks for approval again after 7 days. That is expected in this trial.

## 2. On the phones

1. First phone: open the page, paste the three values, sign in, and enter the other person's email in step 2 of the page.
2. Tap "Copy the link for the other phone" and send it privately.
3. Second phone: open the link, sign in, and share back.
4. Both: tap "Choose their file", then add a pretend entry and tap Sync.

## 3. What to try

- Does an entry from each phone reach the other?
- Add an entry in airplane mode with the page open, then reconnect and sync.
- Come back after more than an hour and sync. Does Google ask again?
- Add the page to the home screen, open it there, paste the link, and sign in.
- Tap "Copy the report" on each phone.

To clean up: delete `shared-budget-trial.json` from each Drive, and delete the Google Cloud project.
