StudyDesk v1.2.4 - Slide-out mobile navigation

This release preserves the existing StudyDesk features and data structure while replacing the crowded mobile bottom navigation with a compact left-side slide-out icon rail.

Mobile navigation updates:
- The bottom horizontal navigation bar has been removed.
- A small menu handle stays on the left edge of phone/tablet screens.
- Tap the handle, or swipe right starting at the left screen edge, to reveal the vertical icon navigation.
- The rail includes every existing section: Overview, Study tracker, To-do list, Classes, Papers & marks, Exam countdown, Subjects, Weekly planner, Focus Room, Mistake tracker, Revision planner, Achievements, Analytics, and Goals & settings.
- Selecting a section closes the rail automatically. The menu handle, Escape key, and a left swipe can close it.
- Navigation buttons have phone-friendly touch targets, accessible labels, and active-page styling.
- Extra bottom breathing room is retained so the hosting-provider badge is less likely to cover the last content. There is no longer a bottom navigation bar for the badge to cover.
- Desktop navigation remains unchanged.
- The service-worker cache name is updated so installed PWAs can receive this release.

Feature and data preservation:
- Existing study tracking, classes, attendance, papers and marks, exams, subjects, weekly planner, focus room, mistake tracker, revision planner, achievements, analytics, goals, reminders, theme, import/export, and profile setup code are retained.
- Existing localStorage data keys and formats are unchanged. This release does not add cloud accounts or cross-device synchronization; the current app still stores its data in the browser/device.

Publish using GitHub + Netlify:
1. Extract this ZIP.
2. Replace the existing files in your StudyDesk GitHub repository with the files inside the studydesk_v122 folder (keep the folder structure).
3. Commit and push to the branch connected to Netlify (usually main).
4. In Netlify, open your site > Deploys and wait for the production deploy to finish.
5. Open the site on your phone and refresh. If an installed PWA still shows the old version, fully close and reopen it. If needed, clear that site's cached data and reopen.

Phone test checklist:
- Open the deployed site at a narrow phone width.
- Confirm the left-edge menu handle is visible.
- Tap it and confirm all 14 navigation icons appear vertically.
- Open each section and confirm the rail closes and the correct section loads.
- Try swiping right from the far-left edge to open and swiping left to close.
- Check that the bottom Netlify badge no longer covers navigation controls.
- Confirm existing saved study data is still present on the same browser/device.
