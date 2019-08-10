Linee Guida per testare i Canali di KOD

Per testare i canali di KOD, non devi essere programmatore, ma devi sapere come essi sono strutturati.
Se non ti trovi bene nel visualizzare i file nel tuo sistema operativo, devi entrare in profondità nelle cartelle, i percorsi sono indicati successivamente, puoi utilizzare un browser web collegandoti al progetto di KOD!.

Struttura dei canali.

I canali visualizzati in KOD si trovano nella cartella "channels" della root di KOD! e sono composti di 2 file: uno per la logica di programmazione l'altro per contenere i dati di configurazione di default. I nomi dei file sono scritti cercando di rispettare il seguente standard:

    1. idcanale.py
    2. idcanale.json
    
L'id canale rispecchia, in parte, la voce del canale che visualizzi su KOD! ma non per tutti i canali è così. Infatti il nome del canale che vedi in KOD! è la voce "name" presente nel file .json.
    
Nella scheda del canale da testare cercheremo di segnalare sempre il file con estensione .py e/o .json, in modo tale che non puoi sbagliare.
![Esempio di canale che non rispetta lo standard](https://raw.githubusercontent.com/wiki/kodiondemand/addon/img/animeleggendari.png)


Il percorso dove trovare i file dei canali cambia a seconda del sistema operativo.
( da controllare )

Windows Desktop: %APPDATA%\Kodi\addons\plugin.video.kod\channels

Windows Store: %LOCALAPPDATA%\Packages\XBMCFoundation.Kodi_4n2hpmxwrvr6p\LocalCache\Roaming\Kodi\addons\plugin.video.kod

Linux:$home/ nome_utente/.kodi/addons/plugin.video.kod\channels

mac OS: /Users/user_name/Library/Application Support/Kodi/addons/plugin.video.kod/channels

Android: data | sdcard | storage/Android/data/org.xbmc.kodi/files/.kodi/addons/plugin.video.kod/channels

iOS: /private/var/mobile/Library/Preferences/Kodi/addons/plugin.video.kod/channels

OpenELEC: /storage/.kodi/addons/plugin.video.kod/channels

OSMC: /home/osmc/.kodi/temp/addons/plugin.video.kod/channels

XBian: /home/xbian/.kodi/temp/addons/plugin.video.kod/channels

![struttura file nel pc](https://raw.githubusercontent.com/wiki/kodiondemand/addon/img//img/struttura-canali-files.png)

OPPURE puoi collegarti a questa pagina con il browser ( firefox, ecc ):
https://github.com/kodiondemand/addon/tree/master/channels
![struttura file sul web](https://raw.githubusercontent.com/wiki/kodiondemand/addon/img//img/struttura-canali-files.png)

Per testare un canale collegati con il browser alla pagina web:
https://github.com/kodiondemand/addon/projects/2

Trovi diverse colonne, quella che ti interessa è:
"Review in progress"
Lì i dev mettono i canali che hanno finito di scrivere e hanno bisogno di essere testati.
Collegati con il tuo account github , clicca sui 3 puntini del canale che vuoi testare e inserisci la dicitura "Test by e il tuo nome", così gli altri sapranno che quel canale è sotto testing. Quindi se nella colonna trovi un canale con la dicitura "Test by qualcuno" sai che quel canale è sotto Testing.

Il test del canale da parte tua permette di scovare delle "sviste" o degli "errori" sfuggiti a chi ha scritto il canale.

Descrizione sommaria del test di un canale.

Il canale di KOD! non è altro che un collegamento verso un sito web che contiene dei contenuti. Quello che tu faresti con il browser, KOD! lo fa meglio, evitandoti inoltre le aperture di pagine non volute.

Una parte del test del canale è il confronto tra la pagina web del sito e quello che visualizzi nella pagina di KOD! Per superare il test le due pagine devono avere gli stessi contenuti.
Una parte del test riguarda la configurazione del canale, se ha determinate voci nella pagina di configurazione. Queste sono descritte nel documento di test.
Inoltre il canale è chiamato da KOD! in voci dove sono richiamati uno  o più o tutti i canali. Vedi per es. Ricerca globale o Novità.
 
