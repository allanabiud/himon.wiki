Himon reads comics from two places: files on your device, and sources added by extensions, such as your own comic
server.

## Choose a storage folder

On the first launch, Himon asks for a folder. Create one just for Himon, for example `Himon`. It keeps downloads,
automatic backups and your local comics there. You can change it later in **Settings → Data and storage**. That doesn't
move your files, so move them to the new folder yourself.

## Add comics from your device

1. In the storage folder, open the `local` folder, or create it if it's missing.
2. Make a folder in it for each series and put its issues inside:

   ```
   Himon/local/
   └── Green Lantern Corps (2006)/
       ├── Green Lantern Corps 001.cbz
       └── Green Lantern Corps 002.cbz
   ```

3. In Himon, open **Browse → Local source**, then the series, and add it to your library.

CBZ, CBR, CB7, CBT and EPUB files work, as do ZIP, RAR, 7Z and TAR archives and plain folders of images. PDF files
don't. Titles, issue numbers and other details come from the `ComicInfo.xml` inside a file when it has one, so comics
tagged from Metron or ComicVine are recognized best.

A series uses the cover of its first issue. To use another one, put an image named `cover.jpg` in the series' folder. For
the series' details, you can also put a `ComicInfo.xml` there.

## Add sources with extensions

Extensions let Himon read from other places, such as your own comic server. They have to be made for Himon, so Mihon
extensions don't work.

1. Install an extension from **Browse → Extensions**. [Himon's own extensions](https://github.com/allanabiud/himon-extensions)
   for comic servers are already listed there. For others, add their store in **Settings → Browse → Extension stores**
   or install their APK.
2. If the extension is shown as untrusted in **Browse → Extensions**, trust it.
3. If it needs setting up, like a server's address, open its settings from the same list. **Check connection** tells
   whether it works.
4. Open the source in **Browse → Sources**, find a series and add it to your library.

Some server extensions also sync your reading progress. Each extension's own page explains what it supports.

To write your own, see the guide in the
[himon-extensions](https://github.com/allanabiud/himon-extensions#writing-an-extension) repo.

An extension can run any code inside the app, so only add stores and trust extensions from people you trust.

## Make it yours

- **Covers:** open the filter button on a series page, then **Display**, to switch between the cover grids and the list
  and to choose the covers per row. **Set as default** in its menu applies your choices to other series.
- **Reading direction:** pages go left to right, except for series marked as manga. Change it for one series from the
  reader, or for all of them in **Settings → Reader**.
- **Backups:** turn on automatic backups in **Settings → Data and storage**.

Something not working? See [Help](Help).
