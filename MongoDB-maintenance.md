# Backup / Restore

## Dump the complete homeVisit database

This command will create a directory `dump-2015-04-28` containing all collections from the database `homeVisit`:

    mongodump -d homeVisit -o dump-2015-04-28

## Restore a homeVisit database dump

The following command will restore a dump created with the command above:

    mongorestore -d homeVisit --dir=dump_2015-04-28/homeVisit --objcheck

If you add the `--drop` flag, all collections will be dropped before importing.

    mongorestore -d homeVisit --dir=dump_2015-04-28/homeVisit --objcheck --drop

_**This is destructive so use with care!**_

# Purge stale item objects

Every new item in a deck creates an item object in the database. They actually are never removed automatically even when they're removed from the deck.

There is a script that deletes all items which are not referenced by any deck:

    node homevisit_components/mongo/purgeStaleItems.js

_**Always make a backup before using this script!**_
