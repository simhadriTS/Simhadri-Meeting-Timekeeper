# Simhadri Meeting Timekeeper

Countdowns, alerts and status for station meetings and reviews. Runs on GitHub Pages with no other server.

## Put it on GitHub (once)

1. On github.com, create a **public** repository named `Simhadri-Meeting-Timekeeper`.
2. Open **Add file > Upload files**. Drag in every file from the unzipped folder (not the zip and not the folder itself), then press **Commit changes**. `index.html` must sit at the top level.
3. Open **Settings > Pages**. Set Source to **Deploy from a branch**, Branch to **main**, folder to **/ (root)**, then **Save**.
4. After a few minutes the site opens at `https://<your-account>.github.io/Simhadri-Meeting-Timekeeper/`.

## Get an admin token (once for each person who updates the schedule)

1. Open https://github.com/settings/personal-access-tokens/new while signed in to the account that owns the repository.
2. Give it a name and an expiry date.
3. Repository access: **Only select repositories**, then choose `Simhadri-Meeting-Timekeeper`.
4. Permissions > Repository permissions > **Contents: Read and write**.
5. Press **Generate token** and copy it.
6. On the site, press **Admin login**, paste the token and press **Sign in**.

Treat the token like a password. Type it only into the site's Admin login box. Never put it in a file, a message or the repository. If a phone or PC is lost, delete its token on the same GitHub page.

The first sign-in creates `schedule.json` in the repository. That file holds all meetings and their status.

## Daily use

- Everyone with the link can view the schedule and get alerts. Only a signed-in admin can change it.
- Admin changes are saved to GitHub a few seconds after they are made. The top button shows Saving, Saved or Not saved.
- Other people see a change after GitHub republishes the site, usually within a few minutes and at most about 10.
- Pop-ups, sound and notifications need the page or installed app to be open. For reminders at other times, use **Alerts > Save calendar file**.
- On a phone, use the browser's **Add to Home screen** or **Install app**.

## Updating the app later

Upload the new files over the old ones. **Do not delete or replace `schedule.json`**: it holds your meetings and their recorded status. Every earlier version of it can be found under the file's **History** on GitHub.
