**BiblioTrack – User Manual**
**Created by David Olivares**

**Introduction**:
BiblioTrack is a single-page application designed to help you organize and manage your personal library. It works fully offline, directly in your browser, without requiring external servers or internet connection. You can use it either with the browser’s built-in storage (localStorage) or by connecting a local folder, where the app will automatically create and update JSON files.

**Installation**:
Download or clone the repository from GitHub.
Make sure you have the following files in the main folder:

`index.html`
`logo.png`
`README.md`
`LICENSE`

No additional dependencies are required. The app runs directly in your browser.

**Running the App**

Option A – Local Browser
- Open the file index.html directly with a modern browser (Chrome or Edge recommended).
- All your data will be saved automatically in the browser’s localStorage. Data remains available as long as you use the same file path and the same browser profile.

Option B – Local Folder (recommended)
- Create a dedicated folder on your computer, for example on the Desktop, and place inside it:
index.html and logo.png.
- Open index.html in your browser.
- From inside the app, use the “Connect local folder” button to select that same folder.
- Once connected, the app will create and maintain three JSON files in that folder:
`bibliotrack_libros.json`
`bibliotrack_wishlist.json`
`bibliotrack_lecturas.json`

These files will be updated automatically every time you add, edit, or delete books, wishlist items, or reading progress. This ensures your data is persistent, portable, and can be backed up easily.

**Main Features**

- Library: 
Add new books with details such as title, author, editorial, category, subcategory, location, purchase date, rating, and summary.
Edit or delete any existing entry.
Each book is automatically assigned a unique ID.
Search and filter using title, author, category, subcategory, or location.
View covers if you provide an image URL (cover loading is optional and disabled by default).

- Wishlist:
Keep track of books you want to purchase or read later.
Fields include title, author, editorial, price, and store link.
Add as many wishlist entries as you need.
Export the wishlist as a PDF for easy printing or sharing.

- Reading Club:
Maintain a list of books you are currently reading.
Add any book from your library to the reading list.
When you finish a book, mark it as completed to remove it from the reading list.

- Cover Images:
You can provide a direct URL to a cover image for each book.
To protect privacy, cover loading is disabled by default. You must enable it manually in the app settings.

- Export and Backup_
JSON: Import or export complete collections (library, wishlist, reading list).
CSV: Export selected fields with semicolon separators for compatibility with spreadsheets.
PDF: Export a well-formatted catalog of your library or your wishlist using jsPDF and AutoTable.

- Storage Options
LocalStorage: Data is saved automatically in your browser and tied to the file path and browser profile.
Local Folder Sync: If you connect a local folder, the app writes the data into JSON files stored in that folder. This method is recommended for persistence and portability.

**How the App Works Internally**:

When you add or edit a book, the entry is stored in memory and immediately saved in localStorage.
If a folder is connected, the JSON files are updated automatically with a small delay to avoid excessive writes.
All views (library table, wishlist, reading club) are rendered dynamically from the current data.
Export options (CSV, PDF) generate files directly in your browser without sending information over the internet.
The error overlay system displays any technical issues and allows you to reload or hide the error message.

**Privacy and Security**:

The app never sends data to external servers.
All operations happen locally in your browser.
The only case where internet access is used is when you enable cover images, which loads images from the provided URLs.

**Tips and Troubleshooting**:

If the app shows an empty library, check if you opened the correct index.html. Each file path has its own localStorage in the browser.
If you moved the file or renamed it, localStorage will appear empty. To avoid this, always use a local folder with JSON synchronization.
If the app cannot write to JSON files, check that you granted permission when selecting the folder.

Recommended browsers are Chrome or Edge, updated to the latest version.

**Author and License**:

BiblioTrack was created by David Olivares.
The project is distributed under the MIT License.
