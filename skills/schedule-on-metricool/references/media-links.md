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

1. Copy the finished files into the week folder, inside the brand folder in the delivery
   folder on the user's computer (the one Google Drive for desktop syncs). Make either folder
   if it doesn't exist.
2. Wait about a minute, then search Drive by file name.
3. Use the file id in the `/view` URL above.

## Brand and week folders

Uploads are organized by brand first, then by week, so old media can be cleared out per brand
in one go:

```
<delivery folder>/
  <brand>/
    2026-12-07_to_2026-12-13/
    2026-12-14_to_2026-12-20/
  <other brand>/
    2026-12-14_to_2026-12-20/
```

- **Brand folder:** one per Metricool brand (`blogId`), named for the brand or channel and kept
  the same every week. Save the name in the profile in memory (`upload_brand_folder`); if it's
  missing, use the brand name from `getBrandSettings` and save it.
- **Week folder name:** the date range the folder covers, `YYYY-MM-DD_to_YYYY-MM-DD`, first publish date to
  last. Example: `2026-12-14_to_2026-12-20`. ISO dates sort in order in Drive.
- **Weekly batch:** one folder per batch, named by the batch window (start date through the end
  Sunday), so a Saturday run covering Sunday to Sunday is `2026-12-13_to_2026-12-20`.
- **One-off post:** use the existing folder whose range covers the publish date. If none does,
  make a Monday-to-Sunday folder for that week.
- **Fixes:** a replacement file goes in the same folder as the post it fixes.
- Never leave files loose in the delivery folder or a brand folder, never put one brand's media
  in another's folder, and never mix weeks in one folder.
- Sharing: a new subfolder (brand or week) inherits the delivery folder's anyone-with-link sharing. If a file
  in it shows as private, treat it as the sharing failure below.

## Cleanup

Metricool keeps its own copy of each file from the moment the post is created, so a week folder
is no longer needed once its last date has passed and every post in it shows as published in
Metricool (`getScheduledPosts`). When a batch runs, list that brand's week folders that are past their
range and tell the user they can be removed. Don't delete them yourself unless the user asks;
nothing in Metricool is ever deleted either way.

## When it fails

- **File shows as private:** the folder lost its anyone-with-link sharing. Ask the user to fix
  it; don't change sharing yourself.
- **File not found yet:** sync hasn't finished. Wait another minute and search again; after
  three tries, tell the user.
- **Metricool rejects the media:** check the spec (`platform-specs-and-validation`): codec,
  resolution, duration, file size.
- **Wrong file went up:** don't delete. Fix with `updateScheduledPost` pointing at the right
  file, or flag it in "Human intervention" if it can't be fixed.
