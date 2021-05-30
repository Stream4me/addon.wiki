# Lista funzioni debug
* [dbg](#dbg)

## dbg
Attiva [l'addon web-pdb](https://github.com/romanvm/kodi.web-pdb) ed apre la finestra del browser per poterlo subito utilizzare.
Utilissimo per fare debugging.

## regexDbg
Apre una finestra di [Regex 101](https://regex101.com) con la regex e il
contenuto della pagina già inseriti (passati come parametro).<br> Usato anche dal [decoratore scrape](https://github.com/kodiondemand/addon/wiki/decoratori#scrape) quando si setta debug=True.
A volte potrebbe essere utile, per casi particolari, richiamarlo a mano

| Parametro  | Descrizione |
|---|---|
|  item | Oggetto di tipo item, se data non è settatto scarica item.url e applica alcune sostituzioni  |
|  patron | La regex da testare  |
|  headers | Eventuali headers personalizzati da utilizzare nel download della pagina  |
|  data='' | Se devi specificare manualmente qual'è il testo per il quale testare la regex  |
