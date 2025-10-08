First ssh into the pi.
In the pi-home-directory:
```
mongodump -d homeVisit -c decks -o dump-2024-05-07-Freiburg
mongodump -d homeVisit -c items -o dump-2024-05-07-Freiburg
mongodump -d homeVisit -c gameconfs -o dump-2024-05-07-Freiburg
scp -r dump-2024-05-07-Freiburg homevisit@v22019058432789940.quicksrv.de:.
```

