Support è un [wrapper](https://it.wikipedia.org/wiki/Wrapper) creato appositamente per facilitare/velocizzare la creazione e il mantenimento dei canali, facendo anche in modo che siano il più possibile "standard".
Contiene:
* decoratori per creare facilmente menu e fare scraping senza preoccuparsi troppo della programmazione in python
* funzioni utili per quando i canali utilizzano temi/servizi esterni famosi, in modo da non dover riscrivere più volte lo stesso scraper (è il caso del tema dooplay di wordpress, usato da parecchi siti)
* funzioni di debug

# Lista funzioni
* menu
* hdpass_get_servers
* dbg

## menu
Decoratore per la creazione dei menu (incluse le thumbnail), da utilizzare per la funzione mainlist.
Utilizza le seguenti variabili:
* film
* tvshow
* anime
* top
* search

film, tvshow e anime creano i corrispettivi menu "di primo livello" (ed i sottomenù,leggi sotto)
![esempio con film e tvshow](https://i.ibb.co/R7wQTFv/film-TVshow.png)

Si tratta di liste, in cui il primo valore è l'url relativo (il dominio è sottinteso quello del canale, se è vuoto è possibile ometterlo) e gli altri tuple che rappresentano i sottomenù, costituite in questo modo:
(nome menu, [url, funzione, argomenti])

Top crea solo menu "di primo livello"

![top](https://i.ibb.co/g71rGwG/top.png)

L'utilizzo è identico a quelli di prima, solo che non possiede il primo valore (e non saranno sottomenù ma menu di primo livello).

search è utilizzato quando nel sito c'è un solo campo di ricerca per tutti i tipi di fonti (ricerca unica per film e serie ad esempio), in sua assenza viene automaticamente creata una voce "cerca" per ogni menu di primo livello, es: Cerca Film...

Il decoratore si occupera poi di includere le impostazioni per l'autoplay e la configurazione del canale

Esempio:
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
