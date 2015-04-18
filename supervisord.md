# supervisord

## Wichtige Kommandos

Startet homeVisit und Hardwareskripts bei Systemstart automatisch (und startet sie auch neu falls sie abschmieren sollten).

    sudo supervisorctl status
    sudo supervisorctl restart homevisit
    sudo supervisorctl stop homevisit
    sudo supervisorctl start homevisit

## Logs anzeigen

    sudo supervisorctl tail -f homevisit
    sudo supervisorctl tail -f button_client_gruen
