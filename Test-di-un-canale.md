Linee Guida per testare i Canali di KOD, Kodi© On Demand.

Per testare i canali di KOD, non devi essere programmatore, ma devi sapere come essi sono strutturati e dove sono localizzati i file del canale per consultarli.
Se non ti trovi bene nel visualizzare i file nel tuo sistema operativo, puoi utilizzare un browser web collegandoti al progetto di KOD.

Struttura dei canali.

I canali visualizzati in KOD si trovano nella cartella "channels" della root di KOD e sono composti di 2 file: uno per il funzionamento l'altro contiene i dati di configurazione di default. I nomi dei file sono scritti cercando di rispettare il seguente standard:

    1. idcanale.py
    2. idcanale.json
    
L'id canale rispecchia, in parte, la voce del canale che visualizzi su KOD ma non per tutti i canali è così. Infatti il nome del canale che vedi in KOD è la voce "name" presente nel file .json.
    

![Esempio di canale che non rispetta lo standard](https://raw.githubusercontent.com/wiki/kodiondemand/addon/img/animeleggendari.png)

Nella scheda del canale da testare cercheremo di segnalare sempre il file con estensione, .py e/o .json, in modo tale che non puoi sbagliare.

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

![alt="struttura file nel pc"](https://raw.githubusercontent.com/wiki/kodiondemand/addon/img/struttura-canali-files.png)

OPPURE puoi collegarti a questa pagina con il browser ( firefox, ecc ):
https://github.com/kodiondemand/addon/tree/master/channels

![struttura file sul web](https://raw.githubusercontent.com/wiki/kodiondemand/addon/img/struttura-canali-web.png)

Per testare un canale collegati con il browser alla pagina web:
https://github.com/kodiondemand/addon/projects/2

Trovi diverse colonne, quella che ti interessa è:
"Review in progress"

In schede singole trovi i canali che devono essere testati.
Nella scheda è indicato il nome del file, con l'estensione, e chi l'ha aggiunto. La dicitura "Test by (qualcuno)" indica che quel canale è in fase di testing, comprensivo di chi lo sta effettuando. Se c'è un canale che non ha la dicitura e vuoi testarlo, collegati con il tuo account github, clicca sui 3 puntini del canale che vuoi testare e inserisci la dicitura "Test by e il tuo nome", così gli altri sapranno che quel canale è sotto testing.

Il test del canale permette di scovare delle "sviste" o degli "errori" sfuggiti a chi ha scritto il canale, e grazie a te possono essere corretti.

Descrizione sommaria del test di un canale.


Il canale di KOD non è altro che un collegamento verso un sito web che contiene dei contenuti. KOD fa quello che tu fai quando visiti uno di questi siti web, ma con KOD puoi farlo contemporaneamente per tutti quelli che desideri.

I test del canale si dividono per aree in cui il canale è richiamato, se singolarmente o con altri canali come ad esempio la ricerca globale.

La prima parte del test è una verifica sulle voci delle impostazioni del canale, e permette di impostarlo per i test successivi.

La parte centrale del test è un confronto tra quello che vedi in KOD e quello che vedi sul sito web del canale.

L'ultima parte è dove il canale viene richiamato assieme a tutti gli altri, vedi "Novità".
