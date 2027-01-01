# STEP Timeline Builder

A free, interactive historical timeline builder developed for LMC’s STEP program. Version 1.5.9.

The app runs entirely in the browser. It does not require an account, a server, or a network connection after the page has loaded.

## Basic usage

1. Open `index.html` in a current browser, or use the published site.
2. Name the project in the header.
3. Add events with **Quick Add** (`Augustine 354–430`) or **New event**. Dates may use BC/AD or BCE/CE.
4. Use **Bulk add** to paste a list, one event per line: `date | title | description | source`.
5. Review the work in **Timeline**, **Vertical**, or **Table**.
6. Add **Periods** when a span of history needs a label and description.
7. If an event falls outside the current date range, use **Show all events** or **Fit to Events**. Vertical and Table always list every event. New timelines fit the date range to the events and periods automatically. Existing saved ranges are kept until you change them.
8. Use **Display** to switch light/dark appearance and BC/AD or BCE/CE labels. New timelines show card descriptions by default. Table view shows descriptions and sources unless you hide the additional columns. Existing display choices are preserved.
9. Export a PNG, PDF, or interactive HTML file for submission. Choose **Overview + event details** when titles, dates, descriptions, images, and sources need to be included. The timeline scales automatically for a typical 15–25 event assignment. Detailed exports stay on one readable timeline page when that is feasible, and otherwise split in chronological order with events distributed evenly.

On the timeline, drag to pan, scroll to move horizontally, and use Ctrl/⌘ plus scroll to zoom. With the timeline focused, arrow keys pan, `+`/`−` zoom, `Home` fits the range, and Up/Down move between events.

## Browser storage limitations

Projects are saved only in this browser’s local storage, under the current site address.

- Work does not sync to another computer, browser, or phone.
- Clearing site data, using a private window, or opening the file from a different location can hide or erase saved projects.
- Images are stored inside the project. Large images can fill the browser’s storage quota.
- If storage is full, the latest edits stay on screen, the app marks them as unsaved, and a warning asks you to download a backup. Do not reload or close the page until that backup is saved.
- A failed save is never reported as successful. Use **Download emergency backup** if the warning appears.

Local storage is convenient for drafting. It is not a reliable long-term archive.

## Backup recommendations

Download a backup before submitting, changing computers, or clearing browser data.

- Use **Download backup** to save a `.step.json` file that includes events, periods, images, and display settings.
- Keep that file with the assignment or in a personal folder.
- Use **Import** to restore a `.step.json` backup. Import creates a new project and does not overwrite the current timeline.
- PNG, PDF, and HTML exports are for viewing or printing. They are not editable backups.
- For graded work, keep both a `.step.json` backup and the requested export.

## Deployment

This repository is a static site. The only required file is `index.html`.

**Local use**

Open `index.html` directly, or serve the folder:

```bash
python3 -m http.server 8765
```

Then visit `http://127.0.0.1:8765/`.

**Vercel**

The production site is [https://step-timeline-builder.vercel.app](https://step-timeline-builder.vercel.app).

1. Connect the GitHub repository `Kithkin22/step-timeline-builder` to Vercel if it is not already connected.
2. Use the repository root as the project directory. No build command or output directory is required.
3. Pushes to `main` update production. Other branches and pull requests create preview deployments.
4. Do not add a backend, environment variables, or paid services. The app is local-only.

**Other static hosts**

Upload `index.html` to any static host, including GitHub Pages. Keep the filename `index.html` so the site opens at the folder root.
