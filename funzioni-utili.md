# Lista funzioni utili
* [hdpass_get_servers](#hdpass_get_servers)


## hdpass_get_servers
Scraper per hdpass.online, per intenderci:

![hdpass](img/hdpass.png)

Esempio di utilizzo:
```python
itemlist = support.hdpass_get_servers(item)
```
Normalmente utilizzato nella funzione findvideos, dato l'item ritorna una itemlist contenente tutti i link presenti

## typo
Funzione per scrivere facilmente titoli con formattazioni "standard", in modo che siano uniformi in tutto l'addon

| Parametro  | Descrizione |
|---|---|
| string | la stringa formattata con le regole specificate qua sotto |
| typography='' | se si vuole, si può specificare la formattazione a parte |

<b>Regole</b> <br> -Se contiene 'submenu', sarà formattato come tale
<br>-Se contiene color 'esadecimale' apparirà del colore specificato,
senza colore di default sarà quello di kod (0xFF65B3DA) <br>
-Se contiene
bold o italic sarà in grassetto o italico