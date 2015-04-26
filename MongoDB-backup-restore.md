Unfortunately we are unable to install `mongorestore` on the Raspi so we have our own dump/restore scripts:

## Dump

    $ homevisit_components/mongo/dump.js dump.json

## Restore

    $ homevisit_components/mongo/restore.js dump.json

Note: The restore script will refuse to insert data into a non-empty database to prevent data loss. Use the following command in `mongo`:

    $ mongo
    > use homeVisit; db.gameconfs.remove({});  db.decks.remove({}); db.items.remove({});
