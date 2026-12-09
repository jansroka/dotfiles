# Hazel

The `hazel` role only sets `TrashSecureDelete`. It does not manage Hazel rules.

Hazel rules live in iCloud Drive (`Hazel/<name>.hazelrules`). Each watched
folder uses Hazel's "Sync to file" setting to keep its rules there.

The rules are not stored in this repo on purpose: the exports embed personal
folder paths and rule names, and this repo is public. `*.hazelrules` is
gitignored as a guard against committing one by accident.

Restore on a new Mac:

1. Install Hazel and sign in to iCloud Drive so the `Hazel` folder syncs.
2. In Hazel, select the watched folder and open its rules.
3. Choose "Use existing sync file…" and pick the file in iCloud Drive.
