# Media links

Metricool takes media as public URLs and copies the file into its own storage when the post is
created. After that, the source link can expire.

## Sources that work

| Source | How | Notes |
|---|---|---|
| Canva export | Pass the export URL | Short-lived is fine |
| Google Drive | `https://drive.google.com/file/d/<id>/view` | Drive must be linked in the Metricool account; file shared anyone-with-link |
| Dropbox | Shared link | Copied automatically |
| Any public https URL | Pass it | Must return the file, not an HTML page |

## The Drive route for locally built files

1. Copy the finished files into the delivery folder on the user's computer (the one Google
   Drive for desktop syncs).
2. Wait about a minute, then search Drive by file name.
3. Use the file id in the `/view` URL above.

## When it fails

- **File shows as private:** the folder lost its anyone-with-link sharing. Ask the user to fix
  it; don't change sharing yourself.
- **File not found yet:** sync hasn't finished. Wait another minute and search again; after
  three tries, tell the user.
- **Metricool rejects the media:** check the spec (`platform-specs-and-validation`): codec,
  resolution, duration, file size.
- **Wrong file went up:** don't delete. Fix with `updateScheduledPost` pointing at the right
  file, or flag it in "Human intervention" if it can't be fixed.
