New to Himon? Start with [Getting started](Getting-started).

## New issues don't show up

- Refresh the series by pulling down on its page. That always checks for new issues.
- For library updates, open **Settings → Library → Smart update**. Each option there makes updates skip some series.
- Issues on a server appear only after the server itself has added them, so update its library first.

## Issues are missing or in the wrong order

Himon takes issue numbers from the file's `ComicInfo.xml` or the server's metadata, and otherwise guesses from the
name. Tag the comic from Metron or ComicVine, then refresh the series.

"Missing issues" only means there is a gap between the numbers Himon found. Annuals, specials and collections don't
count. When the metadata has the number of published issues, the series page shows it, like "12 of 54 issues".

## A server can't be reached

1. Check that the server is running.
2. Open its address in your phone's browser. If it doesn't load there either, the problem is the network or the
   computer's firewall.
3. If the server is at home, make sure the phone is on the same network, and not on a guest Wi-Fi.
4. Compare the address with the one in Himon: tap and hold the server in **Browse**, then **Edit**. A computer's address can change after a restart,
   unless your router reserves it.

## Reading progress isn't synced

- Refresh the series to get progress from the server.
- Progress made offline is sent when the server can be reached again.
- Marking an issue as unread elsewhere doesn't change it in Himon. Mark it as unread in Himon instead.

## Move series to another source

1. Add the new source in **Browse → Add source**.
2. Open **Browse → Migrate** and choose the source you're moving from, then a series. For a single series, you can also use
   **Migrate** in the menu of its page.
3. Choose the sources to search and what to bring along, like categories and what you've read.
4. Check that the match is the right series, then choose **Migrate** to replace the old one, or **Copy** to keep both.

What you've read is matched by issue number, so check it afterwards if the sources number issues differently.

## Report a problem

Search the [existing issues](https://github.com/allanabiud/himon/issues) first, then open a new one with your Himon
version, your Android version and the steps that lead to the problem. **Settings → Advanced → Share crash logs** saves
a log you can attach. Look through it before sharing, as it can contain server addresses and comic names.

Please don't report problems with Himon to Mihon.
