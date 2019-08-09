Support è un [wrapper](https://it.wikipedia.org/wiki/Wrapper) creato appositamente per facilitare/velocizzare la creazione e il mantenimento dei canali, facendo anche in modo che siano il più possibile "standard".
Contiene:
* decoratori per creare facilmente menu e fare scraping senza preoccuparsi troppo della programmazione in python
* funzioni utili per quando i canali utilizzano temi/servizi esterni famosi, in modo da non dover riscrivere più volte lo stesso scraper (è il caso del tema dooplay di wordpress, usato da parecchi siti)
* funzioni di debug

# Lista funzioni
* hdpass_get_servers
* dbg


## hdpass_get_servers
Scraper per hdpass.online, per intenderci:
![hdpass](https://ibb.co/6WJFtH4)
Esempio di utilizzo:
`itemlist = support.hdpass_get_servers(item)`
Normalmente utilizzato nella funzione findvideos, dato l'item ritorna una itemlist contenente tutti i link presenti

## dbg
Attiva [l'addon web-pdb](https://github.com/romanvm/kodi.web-pdb) ed apre la finestra del browser per poterlo subito utilizzare.
Utilissimo per fare debugging