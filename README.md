# Crate

Mobile-friendly playlist builder. No installation, account, paid service, or build step required.

## Enable the website

Open https://github.com/fvmpd2/Crate/settings/pages. Under Build and deployment choose Deploy from a branch, then main and /(root), and Save. Once GitHub finishes deploying, the expected address is https://fvmpd2.github.io/Crate/.

## Import your songs

Open Library and download sample-tracks.csv as a template. Save your spreadsheet as CSV (UTF-8). Word, PDF and Excel .xlsx files are not accepted directly; export a spreadsheet as CSV first.

Required column: title. Recommended: artist. Supply either a tags column with values separated by |, or individual criteria columns such as tempo, energy, mood, vocalist, arrangement, sound source, groove, texture, era feel and setting. Custom criteria columns are supported. Use `mood 1` and `mood 2` to give a song two values under the same Mood filter. Empty cells are skipped and repeated values are saved once. Use consistent spelling for values; filtering is exact.

Example:

```csv
title,artist,tempo,mood,vocalist,sound source
My Song,My Artist,Medium,Hopeful,Female,Acoustic
Another Song,Another Artist,Slow,Peaceful,Instrumental,Electronic
```

Imports add songs; a matching title and artist updates the existing entry. Remove fictional samples using the Library button if desired. The demo includes 50 fictional tracks, each with 10 vibe criteria; their tags are illustrative, not audio analysis.

## Make playlists

Choose Build a mix, clear filters, and select criteria. Search within any tag category and choose **Select all matching** to select every option containing the keyword. A track must match at least one selected option in each selected category. Save the result with a name. Tracks may appear in any number of playlists. Tag edits affect future matching; saved playlists keep their original song membership. Filter by whether a song has a saved YouTube link. Use **Play on YouTube** on a current mix or saved playlist to open its linked songs as a temporary YouTube queue. Unlinked songs are skipped, and queues with more than 50 linked songs open in parts.

## Laptop and phone

Open the same website on both devices. Each browser saves its own library and playlists. To transfer, choose Library > Export library on the first device, send yourself the JSON file, and import it in Library on the second. Import replaces that browser's current library. There is no automatic syncing or shared account.

## Optional audio

To attach MP3s during a CSV import, use **MP3s for this import** before choosing the CSV. Each filename must match a unique CSV song title. You can also attach MP3s separately. Audio is available for the current browser session and must be reselected after reopening. Backups include metadata and playlists, not MP3 files. Imported documents and audio stay in your browser; the app does not upload them to GitHub. Do not commit personal libraries or MP3s into this public repository.

## Automatic YouTube links

In **Library → YouTube matching setup**, enter your own YouTube Data API v3 key. Restrict it to that API and your site's HTTP referrer (for the hosted app, `https://fvmpd2.github.io/*`). Crate remembers the key in this browser. Use **Forget key** to remove it. Automatic matching runs when you open Crate or keep it open into the next Pacific Time day, with up to 100 search attempts per browser per day. A closed page cannot run searches.

CSV imports search for songs with an artist and no attached MP3 or existing YouTube link. Crate prioritises artist Topic releases, official audio, and lyric videos, and skips identifiable music videos and unrequested alternate performances. If an artist has English and Korean names separated by parentheses or square brackets, either spelling can identify the artist. It attaches a suggestion when the title, artist, and upload metadata support a match. Listen to confirm the recording. Use **Find missing YouTube links** to search eligible songs. Crate remembers completed searches that found no match and skips them in later bulk runs. Use **Retry YouTube match** on a song to search it again. Songs interrupted by errors remain eligible.

## Development

Open index.html or serve the folder with any static web server. All application code is in index.html; no external dependencies.
