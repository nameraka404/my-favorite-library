MY FAVORITE LIBRARY 2.0 update files

Files:
- index.html: updated app
- sw.js: cache version update
- manifest.webmanifest: app metadata

IMPORTANT:
1. Before replacing files, open the current app in Safari > Settings and tap データを書き出す. Keep the JSON backup somewhere safe.
2. In the GitHub repository, replace index.html and sw.js with these files. You may also replace manifest.webmanifest.
3. Keep the existing icon.png in the repository; it is not included in this package.
4. After GitHub Pages updates, fully close Safari and reopen the site. If the old display remains, reload once more; the service worker cache is versioned mfl-v2.
5. Confirm that existing books, pages and photos remain. Do not import the backup unless data is missing; import replaces the current database.

This update preserves the IndexedDB database name (mfl-db) and object store/key used by version 1.0.
