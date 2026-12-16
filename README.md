# Simhadri Meeting Timekeeper

Countdowns, alerts, status and mail lists for station meetings and reviews. Runs on GitHub Pages with no other server. This is app version 2.0.

## Updating from the first version

1. Open **Add file > Upload files** in this repository.
2. Drag in `index.html`, `service-worker.js` and `README.md`, then press **Commit changes**. They replace the files of the same names.
3. After a few minutes, open the site and refresh it once. **Admin login** shows the app version.

**Never delete or replace these two files.** They hold your data, and the app creates and updates them by itself:

- `schedule.json`: meetings and their status. Anyone can read it.
- `mail-list.json`: mail IDs, members and private online links. It is locked with the connection key, so it reads as scrambled text.

Every earlier version of both can be found under the file's **History** on GitHub.

## Mail list

1. In the Gmail account that sends the mails, open the Google Sheet **Timekeeper mail list**, tab **Settings**, and copy the cell beside **Connection key**.
2. On the site, sign in as admin, open **Mail list**, paste the key and press **Connect**. Do this once on each device.
3. Add people with **Paste from Excel** (Name, Designation, Mail ID, Group) or **Add person**.
4. The chair and facilitator of each meeting are added by themselves when their designation is in the directory. Use **Members** to add others.

The Google Sheet updates by itself, usually within 15 minutes. Never put the connection key or an admin token in this repository, in a file or in a message.

## Admin token

Open https://github.com/settings/personal-access-tokens/new, choose **Only select repositories** and this repository, set **Contents: Read and write**, generate the token, and paste it only into **Admin login** on the site. If a phone or PC is lost, delete its token on GitHub.

## Daily use

- Everyone with the link can view the schedule and get alerts. Only a signed-in admin can change it or see the mail list.
- Pop-ups, sound and notifications need the page or installed app to be open. Automatic mails do not.
- **Send reminder mail** is in each meeting's details, in Meetings and in Mail list.
