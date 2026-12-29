# What Lilt sends

The Mac version only does the first of these. It doesn't look for new versions and sends no reports.

## To find lyrics and covers

While lyrics are showing, it sends the song's title, artist, album and length to the lyrics and cover services. For the words it asks [LRCLIB](https://lrclib.net). For the cover it asks Spotify, and if Spotify has none, Apple's public search. It needs this to work. It keeps no record of what you play.

## To look for a new version

Soon after it starts, and then once a day, it reads a small public file on GitHub. That says nothing about you or your music.

## Reports, only if you say yes

Lilt asks once whether it may send crash and usage reports. The box starts empty. If you leave it empty, nothing is counted and no reports are sent.

If you tick it:

- **About once a day**, on days you use it, it sends: its version, your Windows build number, display scaling and screen height, ranges for its memory, processor use, late frames and time open, how many searches found lyrics, how often you opened full screen, whether it couldn't find Spotify's panel or button, how the last update went, your Lilt settings, and whether it is your first report this week or this month.
- **After a crash or a freeze**, the next time it starts, it sends where in its own code it stopped and in which part, what kind of crash it was with Windows' number for it, its exact version, and your Windows build number. Three a day at most.

It never sends songs, artists, albums, lyrics, your name, your PC's name, or your files and where they are. There is no number that stands for you or your PC.

**See it yourself.** Right-click the lyrics, then press **See what is sent**. It opens a text file with the exact report.

**Change your mind.** The switch is in the same place. Turning it off stops reports and deletes what was waiting on your PC. Removing Lilt deletes it too. Reports already sent can't be picked out and deleted, because nothing says which were yours.

## What happens to them

They go to a small server that belongs to the person who makes Lilt. It runs at Cloudflare, a hosting company. Only the maker sees the numbers.

- Daily reports are added to totals straight away and not kept one by one. Totals are deleted after 13 months.
- Crash reports are deleted after 90 days.
- Your internet address is not stored or looked at by the server. Cloudflare handles it to deliver the report, as with any website, under [its own privacy policy](https://www.cloudflare.com/privacypolicy/).

**One honest limit.** This is made for a small group of friends. With few people, an unusual answer, such as a rare screen, could let the maker guess whose it is.
