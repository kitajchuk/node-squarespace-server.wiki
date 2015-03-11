This page is for tracking the updates that will be for the 0.2.0 release.

- Load cache async when server starts, prior to login.
- Make cache handle all file reads/writes related therein.
- Async template reads/writes as much as possible for performance.
- Watch files/dirs so that reads don't occur every request cycle.
- Preload template files so the don't read every time they get used.
- Handle sessions with Express, persisting the logged-in state.
