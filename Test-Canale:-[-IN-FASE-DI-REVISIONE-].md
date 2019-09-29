Documento Template per il Test del canale (textile)

Copia-incolla nell'ISSUE aperto da PROJECT.

Specifica, dove possibile, il tipo di problema che incontri, anche se non è presente alcuna voce per indicarlo.
Se hai suggerimenti/consigli/dubbi sui test...Proponili e/o chiedi!

**Quando finisci il test, torna in PROJECT e sposta la scheda del canale testato, nella corrispettiva COLONNA: test non superato o test superato. ( Nota per i DEV, così poi si deve controllare Project per verificare o facciamo anche scrivere una risposta all'ISSUE da chi ha fatto il test, così arriva la notifica?  SENNò come sappiamo ke l'ha finito?)
In caso contrario verrà valutato come da terminare!** 

**Avvertenze:**

Per il test dei canali al momento DEVI utilizzare la versione **MASTER** di KOD!

Quando fai il test puoi spuntare i quadratini con il mouse.
*MA*
Per poter scrivere eventuali problemi: **DEVI** cliccare sul tab **WRITE** dell'ISSUE aperto per il test.

* *SE hai un ERRORE con avviso di LOG, copia IMMEDIATAMENTE l'ERRORE dal file e copialo nell'ISSUE nel punto del TEST*

Se hai problemi non previsti dal test, segnalali aggiungendoli in fondo al test.

***
I file relativi al canale li trovi:
- su browser:
"Apre la pagina dei Canali":https://github.com/kodiondemand/addon/tree/master/channels
- su device nella corrispettiva cartella, .kodi/addons/channels:
Per aprirli non servono programmi particolari un semplice editor di testo è sufficiente.
**- (TODO) CREARE PAGINA CON INDICAZIONI???**

**Test N.1**: Controllo del file .json

Occorrente: file .json

**1. Indica le voci presenti in languages:**

- [ ] ita
- [ ] vos
- [ ] nessuna
- [ ] voce/i errata/e

**2. Verifica che "active" sia true:**

- [ ] true
- [ ] false

Se il campo è "false", dopo aver compilato la risposta, salva il test e **NON** proseguire.
**TEST FALLITO**

**3. Sito per tutti o per adulti**
Verifica campo "adult", se true è un sito con contenuti per adulti.

- [ ] true
- [ ] false

**4. Icone del canale**
Controlla sia presente qualcosa, tra le " " di thumbnail e banner

**in thumbnail:**
- [ ] Presente 
- [ ] Assente

**in banner:**
- [ ] Presente 
- [ ] Assente

**5. Verifica la "CORRETTEZZA" delle voci in "categories":**

Riepilogo voci:

	movie, tvshow, anime, documentary, vos, adult

- [ ] Corrette
- [ ] 1 o più Errata/e
- [ ] Assenti - Non sono presenti voci in categories, in questo caso non puoi continuare il test.

Se le voci sono: Assenti, dopo aver compilato la risposta, salva il test e **NON** proseguire.
**TEST FALLITO**

***

**Test su KOD.**

Entra in KOD -> Canali. Nella lista accedi al canale che stai testando.
**N.B.**: Il nome del canale è il campo **name** nel file .json.

**Test N.2: Pagina Canale**

1. Cerca o Cerca Film...
Cerca un titolo a caso in KOD e lo stesso titolo sul sito. Confronta i risultati.

- [ ] OK
- indica il tipo di problema

**Sezione FILM

**TestN.3: Pagina dei Titoli
*Test da effettuare mentre sei dentro un menu del canale*.
( Questa Parte andrebbe Kopiata per ogni menu del Kanale, magari si è sbajato il contentType (?). Verifikiamo solo su una pagina???)
Voci nel menu contestuale di KOD. Posizionati su di un titolo e controlla se hai le seguenti voci, nel menu contestuale:

1. Aggiungi Film in videoteca

- [ ] Si
- [ ] No

2. Scarica Film

- [ ] Si
- [ ] No

**Fine test menu contestuale

**Fondo pagina dei titoli

3. Paginazione, controlla cia sia la voce "Successivo"

- [ ] Sì
- [ ] NO

**Dentro un titolo

4. Entra nella pagina del titolo e verifica ci sia almeno 1 server(?):

- [ ] Si
- [ ] No

6. Eventuali problemi riscontrati
- scrivi qui il problema/i 

**Sezione Serie TV

Test da effettuare mentre sei nella pagina dei titoli.
Per ogni titolo verifica ci siano le voci nel menu contestuale.

1. Aggiungi Serie in videoteca

- [ ] Si
- [ ] No

2. Scarica Stagione

- [ ] Si
- [ ] No

3. Scarica Serie

- [ ] Si
- [ ] No

4. Cerca o Cerca Serie...
Cerca un titolo a caso in KOD e lo stesso titolo sul sito. Confronta i risultati.

- [ ] Ok
- indica il tipo di problema

5. Entra nella pagina della serie,  verifica che come ultima voce ci sia "Aggiungi in videoteca":

- [ ] Si, appare
- [ ] Non appare

6. Entra nella pagina dell'episodio, **NON** deve apparire la voce "Aggiungi in videoteca":

- [ ] Si, appare
- [ ] Non appare

7. Eventuali problemi riscontrati
- scrivi qui il problema/i 

**Sezione Anime

Test da effettuare mentre sei nella pagina dei titoli. Per ogni titolo verifica ci siano le voci nel menu contestuale.

1. Aggiungi Serie in videoteca

- [ ] Si
- [ ] No

2. Aggiungi 2-3 titoli in videoteca.
- [ ] Aggiunti correttamente
- [Indica eventuali problemi] (copia-incolla per tutti i titoli con cui hai avuto il problema)

- COPIA qui l'ERRORE dal LOG

3. Scarica Serie

- [ ] Si
- [ ] No

4. Rinumerazione

- [ ] Si
- [ ] No

5. Cerca o Cerca Serie...
Cerca un titolo a caso in KOD e lo stesso titolo sul sito. Confronta i risultati.

- [ ] Ok
- indica il tipo di problema

6. Entra nella pagina della serie, verifica che come ultima voce ci sia "Aggiungi in videoteca":

- [ ] Appare
- [ ] Non appare

7. Entra nella pagina dell'episodio, NON ci deve essere la voce "Aggiungi in videoteca":

- [ ] Non appare
- [ ] Appare

8. Eventuali problemi riscontrati
- scrivi qui il problema/i

** TEST PER IL CONFRONTO TRA SITO E CANALE **

TestN.4: Pagina Sito - Menu Canale

Occorrente: Browser, KOD! e il file canale.py ( da browser o da file )
Avviso:
- Sul Browser disattiva eventuali componenti aggiuntivi che bloccano i JS (javascript), li riattivi alla fine del test.

Poichè effettui il Test su ogni pagina, il codice del test viene riportato una sola volta.
Devi copiarlo e compilarlo SOLO per ogni pagina che presenta ERRORI.
Si consiglia per ogni menu del canale di arrivare almeno fino alla 5° pagina. O perlomeno non fermarti alla 1°.
Non vogliamo tu le controlli tutte.

  *Inizio Copia*
- [ ] Voce menu ( del canale dove riscontri errori)

Titoli non corrispondenti:

- [ ] Il totale dei Titoli è diverso da quello del sito. Alcuni Titoli non compaiono.
(Nota: Per i primi test direi di far contattare i DEV, anche nell'ISSUE per questo problema per verificare che non ci sia pagination nel codice. Comunque di indicare questa cosa nel caso ci sia e in quale menù capita! )
- [ ] Appaiono titoli per pagine informative o link a siti esterni. Es: Avviso agli utenti.
- [ ] La lingua, del titolo, è diversa da quella riportata dal sito
- [ ] Non è indicato in 1 o più titoli che sono SUB-ITA
- [ ] Cliccando su "Successivo" non si visualizzano titoli

(- [ ] Non è indicata la qualità: Hd-DVD/rip e altri, nonostante sul sito siano presenti.) lascio o tolgo?

Entra, se ci sono, nei menu dei generi - anni - lettera, verifica che cliccando su una voce si visualizzino i titoli:

- [ ] NO


  *Fine Copia*

  
Test.N8: Ricerca Globale

Per questo test ti consiglio di inserire come UNICO sito quello che stai testando, come canale incluso in: Ricerca Globale -> scegli i canali da includere
Poichè effettui il Test su titoli diversi, il codice del test viene riportato una sola volta.
Devi copiarlo per ogni titolo che testi e presenta ERRORI.
Il test è già compilato con le spunte, dato che devi copiarlo solo in caso di errori. Togli la spunta dove funziona.
Si consiglia di cercare almeno a fino 5 titoli. O perlomeno non fermarti al 1°.

Cerca 5 FILM a tuo piacimento, se il titolo non esce controlla, confronta i risultati sul sito...:

  *Inizio Copia FILM *

controlla ci siano queste voci se titolo è un FILM:

- [ ] inserisci il titolo cercato che da problemi
- [x] Aggiungi in videoteca
- [x] Scarica Film

Per un film a tua scelta prova il download e indica l'esito:

- [ ] inserisci il titolo cercato che da problemi


COPIA L'ERRORE DEL LOG QUI

  *Fine Copia FILM *

controlla ci siano queste voci se titolo è una SERIE/ANIME:  
  
  *Inizio Copia SERIE/ANIME *

controlla ci siano queste voci se titolo è un FILM:

- [ ] inserisci il titolo cercato che da problemi
- [x] Aggiungi in videoteca
- [x] Scarica Serie
- [x] Scarica Stagione

Per una SERIE e per un ANIME a tua scelta prova il download e indica l'esito:

- [ ] inserisci il titolo cercato che da problemi


COPIA L'ERRORE DEL LOG QUI

  *Fine Copia SERIE/ANIME *
  
  
Se il canale ha la parte Novità.

Test.N7: Novità.
Per questo test ti consiglio di inserire come UNICO sito quello che stai testando, come canale incluso in: Novità -> categoria (film, serie o altro )

- [ ] Descrivere il problema

Fine TEST!

SALVA 

Se non hai riscontrato problemi, vai in PROJECT e sposta la scheda nella colonna:
 TEST SUPERATO
altrimenti nella colonna 
 TEST NON SUPERATO!

Grazie mille da tutti.