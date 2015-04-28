# Dump the complete homeVisit database

This command will create a directory `dump-2015-04-28` containing all collections from the database `homeVisit`:

    mongodump -d homeVisit -o dump-2015-04-28

# Restore a homeVisit database dump

The following command will restore a dump created with a command similar to the one above:

    mongorestore -d homeVisit --dir=dump_2015-04-28/homeVisit --objcheck

If you add the `--drop` flag, all collections will be dropped before importing.

    mongorestore -d homeVisit --dir=dump_2015-04-28/homeVisit --objcheck --drop

_**This is destructive so use with care!**_

