# Songs

Original songs by Dan Armstrong, playable in any browser.

Listen here: https://idan-armstrong.github.io/songs/

## How it works

This is a plain GitHub Pages site. `index.html` is the player. It reads the list of MP3 files in the `audio` folder through the GitHub API, so the page updates itself whenever a song is added. `songs.json` is a backup list the page uses if the API is unreachable.

Every song gets its own link, for example:

https://idan-armstrong.github.io/songs/#piratemapsidekick

## Adding a song

Run `Publish-Songs.ps1` again with the new file name:

    .\Publish-Songs.ps1 -Songs "Our Last Roar.mp3"

Or copy the MP3 into `audio`, then commit and push. The site refreshes within a minute or two.

## Limits

GitHub Pages is free. Keep each file under 100 MB and the whole repo under about 1 GB.
