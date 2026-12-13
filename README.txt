EMR OFFLINE APP

Upload ALL files in this folder together to an HTTPS static web host. Open the hosted index.html once while online. The service worker then caches the app for offline reopening. On iPhone, use Safari > Share > Add to Home Screen; on Android, use the browser Install app/Add to Home Screen option when offered.

Opening index.html directly from local files works offline because questions are embedded, but service workers and installation require HTTPS (or localhost).

Scores and missed questions are stored locally per browser/device and do not sync. Clearing site data removes progress.

To publish a revised version, update the CACHE name in service-worker.js and upload all files.
