# Privacy policy – rclone backup client (private)

Last updated: 2026-12-13

This OAuth client is used by a single person (the owner of this repository) with rclone to back up
their own data to their own Google Drive. It is not offered to anyone else.

## Data accessed

- With the Google Drive scope, rclone reads, writes and deletes **backup files in the owner's own
  Google Drive**. These files are encrypted with restic before upload; Google only stores encrypted data.
- The OAuth token is stored only in the rclone configuration on the owner's private server.

## Data use and sharing

- Data is used **only** to create, check and restore the owner's own backups.
- No data is sold, shared with or transferred to third parties.
- No analytics, tracking, advertising or profiling.
- Use of information received from Google APIs adheres to the
  [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
  including the Limited Use requirements.

## Retention and deletion

Backups are kept according to the owner's retention policy and can be deleted at any time.
Access can be revoked at any time at <https://myaccount.google.com/permissions>.

## Contact

Please open an issue in this repository.
