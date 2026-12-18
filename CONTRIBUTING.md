# Contributing tracks to Libreo of Music

This checklist is for catalog additions such as [issue #5](https://github.com/ThilakesB/Libreo-of-music/issues/5). For background on the catalog, see [the local database notes](src/app/docs/LOCAL_DATABASE.md).

## Add an entry

1. Edit [`src/app/data/albumsDatabase.ts`](src/app/data/albumsDatabase.ts). Add one entry to `ALBUMS_DATABASE` and give it a unique string `id`. Don't renumber existing entries.
2. Fill in `title`, `artist` and `youtubeId`. Add the optional `albumName` and `year` when verified. Search the catalog first so the same recording isn't added twice.
3. Use a YouTube video from the artist, label or another authorized uploader. Set `youtubeId` to just the video ID, not the watch URL, and confirm the video plays embedded. Do not upload audio, lyrics or artwork you don't have permission to redistribute. Leave `albumCover` as an empty string, following existing entries, if you don't have a suitable cover URL.

## Check before opening a pull request

- Run `npm ci` and `npm run dev`.
- Search for the entry by song title and artist. Select it and check that the correct recording plays, the cover or fallback displays, and the previous/next controls still work.
- Run `npm run build`.
- In the pull request, link issue #5, list the additions and their official source URLs, and note what you checked. Keep unrelated UI changes out of the PR.
