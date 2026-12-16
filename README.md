# StudyFlow

A mobile-first student planner implemented in plain HTML, CSS and JavaScript, based on the updated StudyFlow Figma design. No build step, account, database, API keys or external dependencies are required.

## Publish with GitHub Pages
1. Extract the ZIP. Create a public GitHub repository named `StudyFlow`.
2. Upload `index.html`, `style.css`, `script.js` and optionally this README directly to the repository root. Do not upload the ZIP itself or a containing folder.
3. Open Settings → Pages → Build and deployment. Choose Deploy from a branch, `main`, `/ (root)`, then Save.
4. After deployment, open `https://YOUR-USERNAME.github.io/StudyFlow/` (use your actual username and repository name). Test it in a private window before submitting the link.

## Demo
- Task 1: Get Started → View Assignments → Add Assignment → fill title/course/deadline → Save Assignment → Back to Home. Try submitting an empty form first. Search for the new assignment, filter, open it, mark it complete and Undo.
- Task 2: Home → View Exams → Cognitive Psychology → Open Study Plan → toggle a checkbox → Finish. The plan includes a clearly labeled connection-error demo; use Retry to recover.
- Refresh the browser to verify local storage. Sample deadlines are initialized relative to the date of first use, so they remain meaningful when the app is first opened. Past dates can be viewed but cannot be selected as a new deadline.

## Implementation notes
- The app uses sample academic data, not real student records. Data stays in the current browser; it does not sync between devices.
- The Figma prototype uses simulated inputs and fixed sample dates; this implementation uses real form inputs, a calendar, filtering and local persistence.
- The navy/blue palette, mobile layout, typography hierarchy, cards, states and task flows are based on the actual Figma design. Figma asset URLs were unavailable in the implementation environment, so local line-icon approximations and a system font fallback are used. Browser system status bars are omitted. The app is not a pixel-identical export.
- The connection error is a demonstration and can also occur when the browser reports it is offline. There is no remote study-plan service.
- AI assistance: ChatGPT generated the implementation; review, test and disclose this assistance in the coursework report.
