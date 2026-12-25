Himon reads comics from two places: files on your device, and your own comic server.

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

Comics in another folder, such as one on an SD card, don't have to be moved. Open **Browse → Add source → Folder** and
choose the folder that has the series' folders in it.

## Open a single file

Open a CBZ, CBR, CB7, CBT or EPUB file from your file manager and choose Himon to read it right away. Nothing is saved
about it: it isn't added to your library or history, and it starts from the first page next time.

## Add your comic server

1. Open **Browse → Add source** and choose the kind of server. So far that's [YACReader](YACReader).
2. Scan the server's QR code or enter its address. **Check connection** tells whether Himon can reach it.
3. Choose a name and an icon if you like, then **Add**.
4. Open the server in **Browse**, find a series and add it to your library.

You can add as many servers as you want. Tap and hold one to pin, change or remove it. Removing a server doesn't remove
its series from your library.

## Make it yours

- **Covers:** open the filter button on a series page, then **Display**, to switch between the cover grids and the list
  and to choose the covers per row. **Set as default** in its menu applies your choices to other series.
- **Reading direction:** pages go left to right, except for series marked as manga. Change it for one series from the
  reader, or for all of them in **Settings → Reader**.
- **Panel by panel:** let Himon zoom in on one panel after the other. See [Guided reading](Guided-reading).
- **Two pages side by side:** turn it on for wide screens in the reader's options, or in **Settings → Reader**.
- **Backups:** turn on automatic backups in **Settings → Data and storage**.

Something not working? See [Help](Help).
