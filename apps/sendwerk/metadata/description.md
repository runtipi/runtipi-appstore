# Sendwerk

Send files as a link or a mail, or ask someone for files with a deadline.

Sendwerk is a file transfer service for your own server. Uploads are chunked and resume after a broken connection, downloads are streamed, and every link can carry an expiry date and a download limit. It also works the other way round: a file request names what is wanted and until when, and the other person uploads without an account. Chunks go to the disk or to an S3 bucket.

## First steps

1. Open the app.
2. Register the first account. Registration asks for the access code that
   Runtipi generated for this app.
3. Send a link, or create a file request.

## Notes

- Chunks and the database live in one volume, `/data`.
- Registration needs the access code, so a public instance does not create
  accounts for whoever finds the page.
- The container runs as uid and gid 10001, which is what this template sets.
