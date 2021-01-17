# Modalità di sviluppo

Se nella directory dell'addon esiste una cartella .git (si presume che gli sviluppatori lavorino direttamente con git), si abiliterà la Dev mode, che abilita
un set di funzionalità atte al [debug](https://github.com/kodiondemand/addon/wiki/funzioni-di-debug) o all'automazione di alcune operazioni ripetitive.

- sarà possibile utilizzare le [funzioni di debug](https://github.com/kodiondemand/addon/wiki/funzioni-di-debug) (per fare in modo che, anche se ci si dimentica di toglierle, l'utente non sia disturbato dalle loro azioni)
- verrà disabilitato [l'updater](https://github.com/kodiondemand/addon/wiki/aggiornamenti) in modo da non darsi fastidio a vicenda
- apparirà un nuovo menu contestuale in tutte le schermate, itemInfo, che mostra l'oggetto Item selezionato sottoforma di JSON