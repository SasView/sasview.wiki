How to update the publications website
======================================

The [publications website](http://www.sasview.org/publications/), is linked to the [github markdown page](https://github.com/SasView/sasview.github.io/blob/master/publications.md). The markdown is automatically updated through a process connecting a [Zotero](https://www.zotero.org/) database to the [saspubs](https://github.com/SasView/saspubs) repository.

## How to add publications to the list

An automated process is used to edit publications.md and then push to github. Any edits to the markdown page not done by the automated process will be overwritten. The safest way to edit the page is to update the Zotero database.
1. **Gain access to the Zotero database:** Zotero is a free cloud-based database system for cataloging bibliographies. Create a Zotero account if you do not have one, and then request access to the [Sasview group](https://www.zotero.org/groups/2309096/sasview). [@ajj](https://github.com/ajj), [@butlerpd](https://github.com/butlerpd), [@smk78](https://github.com/smk78), and [@krzywon](https://github.com/krzywon) are the administrators of the group.
2. **Download and configure the Zotero client:** [Download the client](https://www.zotero.org/download/) (available for all platforms), and install it. The free version only offers a limited amount of storage space and the default settings will automatically download PDF and image files to the database. To prevent the database from filling up, under client preferences, on the general tab of file handling, de-select all automatic file attachments.
3. **Start using Zotero:** Zotero has published a [quick start guide](https://www.zotero.org/support/quick_start_guide). To add a publication to the list, the easiest way is to [add an item by an ID](https://www.zotero.org/support/adding_items_to_zotero#add_item_by_identifier), which can include a DOI, ISBN, or PubMed ID.
4. **Sit back and wait:** Once an item has been added to Zotero, the automated process will do the rest.

## Zotero Usage and Notes

## Automatic Updates
Automatic updates are handled via a shell script that is run on the DANSE server. The shell script runs a series or python scripts that check for changes to the Zotero database.
1. **Script repository:** All python and shell scripts used in the automated process can be found at [https://github.com/SasView/saspubs](https://github.com/SasView/saspubs), administered by [@ajj](https://github.com/ajj) and [@krzywon](https://github.com/krzywon).
2. **Shell script:** The [shell script](https://github.com/SasView/saspubs/blob/master/push_updates.sh) assumes an argument is passed to it with the location on a github key file. If the key file is valid, the latest versions of both the saspubs and [sasview.github.io](https://github.com/SasView/sasview.github.io) repositories are pulled in. Invalid files or no file passed result in an error and the script halts. The [instrument_zotero_feed.py](https://github.com/SasView/saspubs/blob/master/instrument_zotero_feed.py) script checks for any changes to the Zotero database and modifies a publications.md file. This file is copied to the local sasview.github.io and any changes are then pushed to github. 
3. **Server setup:** The DANSE server stores the saspubs and sasview.github.io repositories in parallel paths. A github key file is stored on the server and is used to pull and push directly from github. A cron job passes the keyfile location to the shell script every five minutes which then updates the publications.md file.