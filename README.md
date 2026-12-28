# continuity-backup

Runs every night on GitHub's servers (no Mac needed):

1. Exports the HBNF Supabase database.
2. Checks the export can be read.
3. Encrypts it with your age key (only the public recipient key is stored here).
4. Uploads it to the Google Drive folder "Project Backup Staging", keeping the newest 14.
5. Writes `last_backup.json` to the same folder with status "done" or "failed" and the time. START_HERE's 36-hour health check reads this file.

Run it by hand any time: Actions tab, "nightly-backup", "Run workflow".

## One-time setup (owner, about 5 minutes)

1. **Google service account.** In Google Cloud Console, create a project, enable the Google Drive API, create a service account, and create a JSON key for it.
2. **Share the Drive folder.** In Google Drive, open "Project Backup Staging" and share it with the service account's email address (Editor).
3. **Add four repository secrets** (Settings, Secrets and variables, Actions):
   - `GDRIVE_SA_JSON`: the full contents of the JSON key file.
   - `DRIVE_FOLDER_ID`: the folder's ID (the long string at the end of its Drive URL).
   - `AGE_RECIPIENT`: the public key from `DU_DATABASE_AGE_RECIPIENTS.txt` on your Mac. This is safe to store. Do not copy the identity file.
   - `SUPABASE_DB_URL`: the HBNF project's direct Postgres connection string (Supabase, Project Settings, Database).
4. Run the workflow once by hand and confirm `last_backup.json` appears in Drive with status "done".

## Notes
- Restores need the age identity file, which stays only on your Mac in `Recovery-Key`.
- Failures show up as a red run in Actions (GitHub emails you) and as status "failed" in `last_backup.json`.
