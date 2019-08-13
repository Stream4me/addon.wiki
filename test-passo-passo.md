Prova pratica passo passo del test, parte prima.

# Preparazione del Piano di lavoro.

Ovvero prepariamo ciò che serve prima di effettuare il test.

### Un Test pratico del canale: serieHD.

Per il test del canale hai bisogno di essere registrato su github.com.
(da verificare se fattibile con i permessi limitati all'area project)

Per il test hai bisogno di 2 soli strumenti: il browser e KODI©. In tal modo, non hai bisogno di andare a cercare i vari files nel tuo pc, le istruzioni inoltre sono uguali per tutti i sistemi operativi o browser utilizzati. La maggior parte dei punti del test è un confronto, tra ciò che vedi sul tuo browser e ciò che vedi sul canale di KOD!.

Apri il tuo browser e vai a questo indirizzo:

https://github.com/kodiondemand/addon/projects/2

è il link del progetto "Canali". In questo spazio vengono inseriti i canali che sono stati scritti e hanno bisogno di essere testati.

Le fasi di lavorazioni dei canali, sono suddivise in colonne. Quella che interessa la fase di test è:
"Review in progress" (1)
[fig.1]
![fig.1](https://raw.githubusercontent.com/wiki/kodiondemand/addon/img/project-canali-numerati.png)

I canali sono invece suddivisi in schede(2). Se ci sono delle schede con la dicitura "Testing by 'nickname'" allora quel canale è in fase di testing e se ne sta occupando 'nickname'. La mancanza di tale voce, indica che nessuno ha preso in carico il test per quel canale. Se vuoi farlo tu, devi collegarti al tuo account github se ne hai già uno, altrimenti dovrai creartene uno
Supponiamo tu abbia già un account ed effettuato l'accesso, cliccando sui 3 puntini della scheda avrai l'opzione "edit note", cliccala e aggiungi la dicitura "testing by e il tuo nickname", indicherai agli altri che tu hai preso in carico quel canale.
.[fig.2]![fig.2](https://raw.githubusercontent.com/wiki/kodiondemand/addon/img/scheda-seriehd-testingby.png)
Nella scheda del canale è indicato il file, nel caso specifico: seriehd.py. Questo è uno dei 2 file che caratterizzano un canale su KOD!. l'altro file ha lo stesso nome ma cambia di estensione. In questo caso è: seriehd.json.

## Prepariamo il piano di lavoro

Accedi alla pagina:
https://github.com/kodiondemand/addon/wiki/Template-per-l'issue-per-il-test-del-Canale
per seguire i passi del test copia la pagina da Test N.1 fino alla fine.

Torna alla scheda del canale che hai preso in carico. Clicca di nuovo sui 3 puntini e clicca "Convert to issue"
Dopo "Testing by [il tuo nickname]", incolla il test. Clicca sul pulsante verde "Convert to issue".
<img src="https://raw.githubusercontent.com/wiki/kodiondemand/addon/img/opzioni-scheda-canale.png" alt="fig.3" align="top")
Raggiungi con il browser questo indirizzo:

https://github.com/kodiondemand/addon/tree/master/channels

questa pagina contiene tutti i canali di KOD!. Scorrila fino a trovare seriehd.py, come noterai tutti i file sono del tipo nome.py e nome.json.
[fig.5]
![fig.5](https://raw.githubusercontent.com/wiki/kodiondemand/addon/img/file-canale.png)

Ora apri la pagina relativa a seriehd.json e a seriehd.py.

L'ultima cosa che serve è aprire la pagina del sito, corrispondente a seriehd. Ma a quale indirizzo, url, corrisponde il canale seriehd?? Prima vediamo qual'è l'id corrispondente del canale nel file .json:[fig.6]
![fig.6](https://raw.githubusercontent.com/wiki/kodiondemand/addon/img/file.id-json.png) 
Come vedi dalla figura (3) l'id è seriehd.

Ora apri la pagina:

https://github.com/kodiondemand/addon/blob/master/channels.json

accanto a seriehd che è l'id del canale troviamo l'url, la parte evidenziata nella figura.
[fig.7]![fig.7](https://raw.githubusercontent.com/wiki/kodiondemand/addon/img/channels.json.png)

Ora copia l'url e incollalo in una finestra del browser per aprire il sito. Questo è il sito corrispondente al canale che stai testando.

Ora apri KODI, ed accedi a KOD!.

Riepilogo: del piano di lavoro.
Pagine web da utilizzare: 1 pagina per seriehd.py, 1 per seriehd.json, e 1 per il sito, 1 pagina dove hai copiato il test e convertito in issue.
KODI aperto con l'accesso a KOD!

[fig.8]![fig.8](https://raw.githubusercontent.com/wiki/kodiondemand/addon/img/piano-di-lavoro.png)

Hai ultimato la prima parte, il piano di lavoro è pronto.
Segui le parti successive per iniziare a testare il canale.
