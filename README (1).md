# Weekly Planner

Weekly Planner is a React web app for organising tasks from Monday to Sunday. Each task belongs to a calendar date. The planner highlights today and shows how many tasks you have completed in the selected week.

[Open the planner online](https://weekly-planner-download-9ca3.premiumsubscriptio9.chatgpt.site) · [Download the project ZIP](https://weekly-planner-download-9ca3.premiumsubscriptio9.chatgpt.site/Weekly-Planner-App.zip)

## Open the planner offline

1. Extract `Weekly-Planner-App.zip` and open the `weekly-planner` folder.
2. Double-click **Open-Planner.html**. This file includes the app and runs offline in a modern desktop browser.

## Plan your week

1. Select **+ Add task** under Friday to fill in Friday’s date.
2. Type a task such as **Revise spectroscopy** and select **+ Add task** beside the date field. The task appears under Friday.
3. Tick the task’s checkbox when you finish. The weekly completion count updates immediately. Untick it to mark the task as open again.
4. Use the week arrows to browse your schedule or **Today** to return to the current week. Select **×** beside a task to delete it.

You can also choose any date in the form. After you add the task, the planner opens the week containing that date.

## Where tasks are saved

The planner saves tasks in your browser using `localStorage`. To see them again, open the same site or offline file in the same browser profile. The online planner, offline file and development server each have a separate task list. Clearing browser data can erase saved tasks. For offline use, keep the HTML file in the same location.

## Run the source code

For development, use Node.js 22 or newer with npm. Open a terminal in the extracted folder containing `package.json` and run:

```sh
npm ci
npm run dev
```

Open the local URL printed in the terminal. Changes to the source appear in the browser as you save them.

To build and check the production site locally, run:

```sh
npm run build
npm run preview
```

Vite writes the production site to `dist/`. The bundled `Open-Planner.html` is a snapshot of the distributed version. Use the preview URL to check your newly built version.

## Project files

| File | Purpose |
| --- | --- |
| `Open-Planner.html` | Ready-to-open offline app |
| `index.html` | Entry page used by Vite |
| `src/main.jsx` | React interface, task actions and browser storage |
| `src/dates.js` | Local calendar dates, Monday week starts and week navigation |
| `src/style.css` | Seven-column desktop layout and stacked days on smaller screens |
| `package.json` and `package-lock.json` | Project commands and dependency versions |
| `LICENSES.txt` | License notices for bundled libraries |
