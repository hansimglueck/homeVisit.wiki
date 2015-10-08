# Backup / Restore

## Dump the complete homeVisit database

This command will create a directory `dump-2015-04-28` containing all collections from the database `homeVisit`:

    mongodump -d homeVisit -o dump-2015-04-28

In case we want to dump just the decks and not the recordings and sessions, we better use single dump-commands per collection (decks, items). Plus eventually gameconfs - just to set a new startdeck.
This will store these collections all in the same dump-folder, which can be restored at once like below...

    mongodump -d homeVisit -c decks -o dump-2015-04-28
    mongodump -d homeVisit -c items -o dump-2015-04-28
    mongodump -d homeVisit -c gameconfs -o dump-2015-04-28


## Copy Dump to PI

To restore the database-dump we just made on a single raspi, we use scp:

    scp -r USER@HOST:dump-2015-04-28 .


## Restore a homeVisit database dump

The following command will restore a dump created and copied with the commands above:

    mongorestore -d homeVisit --dir=dump-2015-04-28/homeVisit --objcheck

If you add the `--drop` flag, all collections will be dropped before importing.

    mongorestore -d homeVisit --dir=dump-2015-04-28/homeVisit --objcheck --drop

_**This is destructive so use with care!**_

# Purge stale item objects

Every new item in a deck creates an item object in the database. They actually are never removed automatically even when they're removed from the deck.

There is a script that deletes all items which are not referenced by any deck:

    node homevisit_components/mongo/purgeStaleItems.js

_**Always make a backup before using this script!**_


# MongoShell

Every now and then we have to clean the recordings from the database on the pi.
Make sure they are already uploaded!

    mongo

opens up the mongo-shell

    use homeVisit
    db.recordings.find().count()
    db.recordings.remove({})

# Repair corrupt DB-files

After not shutting down correctly, very likely the database-files get corrupted.
This is how shellscripts/repair_db is fixing it.


    sudo /etc/init.d/mongod stop
    sudo mongod --dbpath /var/lib/mongodb/ --repair
    sudo chown -R mongodb:nogroup /var/lib/mongodb/
    sudo /etc/init.d/mongod start

Now I suggest we should switch to always repair on startup...
For this, add first two lines of code in /etc/init.d/mongod in start_server()-function

    start_server() {
            sudo $DAEMON --dbpath $DATA --repair
            sudo chown -R $DAEMONUSER:nogroup $DATA
    # Start the process using the wrapper
                start-stop-daemon --background --start --quiet --pidfile $PIDFILE \
                            --make-pidfile --chuid $DAEMONUSER \
                            --exec $NUMACTL $DAEMON -- $DAEMON_OPTS
                errcode=$?
            return $errcode
    }

