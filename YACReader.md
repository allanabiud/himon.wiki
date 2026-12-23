The YACReader extension reads comics from your own YACReaderLibrary server and keeps your progress in sync.

## Setting it up

You need YACReaderLibrary 10.6 or newer with its server turned on, and a device on the same network.

1. In Himon, open **Browse → Extensions** and install YACReader.
2. Open its settings and enter the **Server address** shown in YACReaderLibrary's server settings, like `192.168.1.10:8080`. **Check connection** tells whether Himon can reach it.
3. Open **Browse → Sources → YACReader** and add the series you want to your library.

YACReaderLibrary has no login, so don't open its server to the internet. Use a VPN to read away from home.

## Finding comics

Besides all your series, the source lists what you started reading, your favorites, and your reading lists, smart lists and labels. Each list opens like a series, with its comics in the order of the list, and each favorite opens on its own. Lists and favorites are changed in YACReaderLibrary.

The search understands YACReader's own queries, like `characters:joker` or `writer:snyder and read:false`.

## Reading progress

What you read in Himon is sent to the server, once it can be reached if you were offline. Refresh a series to get what you read elsewhere. If a comic was opened more recently somewhere else, the server keeps that progress.

## Ratings

Tap the stars of a series to rate its comics. The ratings are saved in YACReaderLibrary, so the server has to be reachable. The series shows their average.

## Downloads

CBZ files are downloaded as they are. Comics in other formats are downloaded page by page, and so is everything if **Save as CBZ archive** is off in the download settings.

## Details of a series

Publishers, creators, characters, teams, release dates and issue counts come from the metadata in YACReaderLibrary. Trade paperbacks, annuals and other special issues are told apart by the metadata's format.

## Problems

- **New comics don't show up:** tap **Scan for new comics** in the extension's settings, then refresh the series in Himon.
- **The server can't be reached:** open its address in the phone's browser. If that fails too, check the network and the computer's firewall.
