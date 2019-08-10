Support è un [wrapper](https://it.wikipedia.org/wiki/Wrapper) creato appositamente per facilitare/velocizzare la creazione e il mantenimento dei canali, facendo anche in modo che siano il più possibile "standard".
Contiene:
* decoratori per creare facilmente menu e fare scraping senza preoccuparsi troppo della programmazione in python
* funzioni utili per quando i canali utilizzano temi/servizi esterni famosi, in modo da non dover riscrivere più volte lo stesso scraper (è il caso del tema dooplay di wordpress, usato da parecchi siti)
* funzioni di debug

# Lista decoratori
* menu
* scrape

# Lista funzioni utili
* hdpass_get_servers

# Lista funzioni debug
* dbg

## menu
Decoratore per la creazione dei menu (incluse le thumbnail), da utilizzare per la funzione mainlist.
Utilizza le seguenti variabili:
* film
* tvshow
* anime
>creano i corrispettivi menu "di primo livello" (ed i sottomenù,leggi sotto)
![esempio con film e tvshow](https://i.ibb.co/R7wQTFv/film-TVshow.png)
>Si tratta di liste, in cui il primo valore è l'url relativo (il dominio è sottinteso quello del canale, se l'url relativo è vuoto è possibile ometterlo) e gli altri tuple che rappresentano i sottomenù, costituite in questo modo:<br>
(nome menu, [url, funzione, argomenti])
```python
film = [
      # (nome menu, [url, funzione, argomenti])
        ('HD', ['', 'menu', 'Film HD Streaming']),
        ('Generi', ['', 'menu', 'Film per Genere']),
        ('Anni', ['', 'menu', 'Film per Anno'])
    ]
    tvshow = ['/serietv/',
        ('Per Lettera', ['/serietv/', 'menu', 'Serie-Tv per Lettera']),
        ('Per Genere', ['/serietv/', 'menu', 'Serie-Tv per Genere']),
        ('Per anno', ['/serietv/', 'menu', 'Serie-Tv per Anno'])
    ]
```
* top
>crea solo menu "di primo livello"
![top](https://i.ibb.co/g71rGwG/top.png)
>L'utilizzo è identico, solo che non possiede il primo valore (e non saranno sottomenù ma menu di primo livello).
```python
top = [('Novità',['', 'peliculas', 'new', 'tvshow']),
           ('Aggiornamenti', ['', 'peliculas', 'last', 'tvshow']),
           ('Popolari', ['', 'peliculas', 'most_view', 'tvshow'])]  
```
* search
>search è utilizzato quando nel sito c'è un solo campo di ricerca per tutti i tipi di fonti (ricerca unica per film e serie ad esempio), in sua assenza viene automaticamente creata una voce "cerca" per ogni menu di primo livello, es: Cerca Film...

Il decoratore si occupera poi di includere le impostazioni per l'autoplay e la configurazione del canale

Esempio comprensivo di tutti i campi:
```python
@support.menu
def mainlist(item):
    film = [
      # (nome menu, [url, funzione, argomenti])
        ('HD', ['', 'menu', 'Film HD Streaming']),
        ('Generi', ['', 'menu', 'Film per Genere']),
        ('Anni', ['', 'menu', 'Film per Anno'])
    ]
    tvshow = ['/serietv/',
        ('Per Lettera', ['/serietv/', 'menu', 'Serie-Tv per Lettera']),
        ('Per Genere', ['/serietv/', 'menu', 'Serie-Tv per Genere']),
        ('Per anno', ['/serietv/', 'menu', 'Serie-Tv per Anno'])
    ]
    top = [('Novità',['', 'peliculas', 'new', 'tvshow']),
           ('Aggiornamenti', ['', 'peliculas', 'last', 'tvshow']),
           ('Popolari', ['', 'peliculas', 'most_view', 'tvshow'])]  
    search = ''

    return locals()
```

## scrape
Decoratore per fare lo scraping vero e proprio, è un interfaccia alle funzioni di alfa/pelisalacarta che permette di fare uso quasi soltanto delle regex.
Utilizza le seguenti variabili:<br>
* patron
> Si tratta della regex vera e propria, quella che deve ottenere i titoli, l'url e tutte le informazioni di un film/serie.<br>
> Deve essere costituita solo da [named capturing groups](https://www.regular-expressions.info/named.html), i quali possono essere:<br>
>['url', 'title', 'title2', 'episode', 'thumb', 'quality', 'year', 'plot', 'duration', 'genere', 'rating', 'type', 'lang']<br>
>Questi possibili nomi sono abbastanza auto-esplicativi, inoltre scrape effettua già di per se operazioni "di bonifica", come ad esempio inserire il dominio quando manca nell'url scrapato(url relativo) o anche convertire duration in secondi (per essere meglio interpretato da kodi)<br>
```python
patron = r'div class="card-image">.*?<img src="(?P<thumb>[^ ]+)" alt.*?<a href="(?P<url>[^ >]+)">(?P<title>[^<[(]+)<\/a>.*?<strong><span style="[^"]+">(?P<genre>[^<>0-9(]+)\((?P<year>[0-9]{4}).*?</(?:p|div)>(?P<plot>.*?)</div'
```
* patronBlock
>Nel caso la parte contenente i contenuti fosse indistinguibile da altri contenuti (ed è quindi necessario fare scraping solo di un pezzo di html), è possibile scrivere una regex per ottenere parte di codice, che poi sarà processata da 'patron'.<br>
>E' possibile inoltre che questa regex ritorni più pezzi di codice (ad esempio se è una lista di episodi divisa per stagione).<br>
>patronBlock può contenere i seguenti [named capturing groups](https://www.regular-expressions.info/named.html): block, lang, quality<br>
>in block ci va il blocco (pezzo) di codice da processare poi con 'patron', lang e quality invece vanno a sovrascrivere le omonime proprietà in patron, questo è utilissimo quando le info riguardo alla lingua (ITA/SUB-ITA) e la qualità sono presenti una sola volta (riprendendo l'esempio di prima, se la lingua viene indicata stagione per stagione) <br>
```python
patronBlock = r'(?P<block><div class="sp-head[a-z ]*?" title="Espandi">\s*STAGIONE [0-9]+ - (?P<lang>[^\s]+)(?: - (?P<quality>[^-<]+))?.*?[^<>]*?</div>.*?)<div class="spdiv">\[riduci\]</div>'
```
* patronNext
>Regex che deve ottenere il link alla prossima pagina, basta un semplice capturing group
```python
patronNext='<a class="?page-link"? href="?([^>]+)"?><i class="fa fa-angle-right">'
```
* action
>La funzione che deve partire quando si apre un risultato ottenuto da scrape, se omessa è di default findvideos (la funzione standard per ottenere le fonti)
* blacklist
>Lista contenente titoli da NON visualizzare
```python
# esclusione degli articoli 'di servizio'
blacklist = ['BENVENUTI', 'Richieste Serie TV', 'CB01.UNO &#x25b6; TROVA L&#8217;INDIRIZZO UFFICIALE ',
             'Aggiornamento Quotidiano Serie TV', 'OSCAR 2019 ▶ CB01.UNO: Vota il tuo film preferito! 🎬',
             'Openload: la situazione. Benvenuto Verystream', 'Openload: lo volete ancora?']
```
* data
>La pagina html da processare, se omessa di default viene scaricata e al sorgente vengono applicate alcune sostituizioni atte a renderla "più standard".<br>
>A volte può essere utile avere il codice html della pagina per effettuare azioni di conseguenza
```python
data = support.httptools.downloadpage(item.url, headers=headers).data
if 'https://vcrypt.net' in data:
    patron = '(?:<br /> |<p>)(?P<title>[^<]+)<a href="(?P<url>[^"]+)"'
else:
    patron = '<br /> <a href="(?P<url>[^"]+)" target="_blank" rel="noopener[^>]+>(?P<title>[^<]+)</a>'
```
* headers
>Gli header da passare quando scrape scarica la pagina (inutile se data è passato), a volte i siti danno risultati diversi, ad esempio di browser in browser, o non permettono di vedere la pagine se non hai prima visitato quella precedente (Referer)
```python
headers = [['Referer', host]]
```
* debug
>Se messa a True non appena la funzione viene chiamata, si aprirà una pagina di [regex101](https://regex101.com) contenente il codice html scaricato (o i singolo blocchi, se patronBlock è impostato) e la regex contenuta in 'patron'.<br>
>Creata appositamente per testare le regex senza il bisogno di stamparsi nei log la pagina e copia-incollare tutto

Inoltre è possibile creare degli [hook](https://www.pierov.org/2011/06/10/cosa-sono-gli-hook/) creando funzioni con i seguenti nomi:
* itemHook(item)
>Chiamata ogni qualvolta un item sta per essere aggiunto, prende come parametro item e deve ritornare l'item con tutte le modifiche che ritieni neccessarie.
```python       
def itemHook(item):
    item.show = item.episode + item.title
    return item
```
* itemlistHook(itemlist)
>Chiamata quando tutti gli item (risultati) sono stati aggiunti, nel caso sia necessaria una manipolazione "finale" (rimozione/accorpamento duplicati?).<br>
>Attualmente non è ancora stata utilizzata quindi non ci sono esempi
* fullItemlistHook(itemlist)
>Chiamata poco prima di ritornare l'itemlist a kodi, contiene non solo i risultati dello scraping ma anche gli item "di contorno"("Successivo", "Aggiungi in videoteca" ecc..).<br>
>Non c'è un vero e proprio motivo per cui è stato aggiunto, ma potrebbe risultare utile per casi molto particolari (ed è quindi meglio partire preparati)

## hdpass_get_servers
Scraper per hdpass.online, per intenderci:

![hdpass](https://i.ibb.co/XCkt57z/hdpass.png)

Esempio di utilizzo:
```python
itemlist = support.hdpass_get_servers(item)
```
Normalmente utilizzato nella funzione findvideos, dato l'item ritorna una itemlist contenente tutti i link presenti

## dbg
Attiva [l'addon web-pdb](https://github.com/romanvm/kodi.web-pdb) ed apre la finestra del browser per poterlo subito utilizzare.
Utilissimo per fare debugging
