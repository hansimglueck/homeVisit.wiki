# supervisord

Starts homeVisit and all hardware scripts automatically at system boot. If a script crashes or is killed supervisord restarts it.

## Important commands

    sudo supervisorctl status
    sudo supervisorctl restart homevisit_server
    sudo supervisorctl stop homevisit_server
    sudo supervisorctl start homevisit_server

## Show logs

    sudo supervisorctl tail -f homevisit
    sudo supervisorctl tail -f button_client_gruen
