# VIDEOTECA

Serve a salvarti film e serie per vederli successivamente.
Questo è particolarmente utile per le serie, dato che di default le puntate già viste vengono segnalate come tali.<br>
Inoltre se non hai finito di guardare una puntata (o un film) viene salvato il punto in cui sei arrivato, indipendentemente dalla fonte (puoi iniziare a guardare da un server e continuare il giorno dopo da un'altro).<br> 
Ovviamente si aggiornerà in automatico con  l'uscita di nuovi episodi (se sono serie TV o cartoon), puoi modificare quando e se cercare nuovi episodi da impostazioni -> videoteca -> configura videoteca.

Se hai fatto la prima configurazione, i contenuti aggiunti si aggiungeranno in automatico anche alla libreria di Kodi, permettendo quindi di mostrarli sottoforma di widget nel menu principale di Kodi.

##Come aggiungere un contenuto alla videoteca

Esiste un apposito pulsante nel menu contestuale e nella lista dei server (per i film) e delle puntate (per le serie/anime)

![Menu contestuale](img/videoteca-menu-contestuale.png)
_Menu contestuale (su pc/Mac tasto dx del mouse, su android/iOS tenendo  premuto a lungo sulla voce selezionata e su tvbox con il tasto ok del telecomando)_

![Film](img/videoteca-interno.png)
_Aggiungi in libreria sezione film/serie tv_

## File salvati
Aggiungendo un contenuto, nella cartella che avete scelto (di default .kodi/userdata/addon_data/plugin.video.kod/videolibrary/) vengono aggiunti 3 file:

* TITOLOfilmSerie[canale].json: racchiude tutte le informazioni del film o serie tv: attori ruolo, link a locandina e fanart, e link al canale da dove è stato trovato.
* TITOLOfilmSerie[tt<imdb_id].nfo: sarebbero delle info aggiuntive tra cui se il filmato è stato già visto o meno (per approfondimenti [**Wiki Kodi**](https://kodi.wiki/view/NFO_files))
* TITOLOfilmSerie.strm: contiene il link allo streaming comprensibile a kodi.

La cartella può essere modificata dalle impostazioni e si può scegliere sia un percorso locale che in rete:
* Locale: [Cliccando sul tasto back per android o con il tasto backspace per Windows (Clicca per visualizzare il video)](https://t.me/c/1418256809/82001)
* In rete: è possibile usare una cartella di rete (ad esempio un NAS) usando il comando **CONDIVISIONE DI WINDOWS (SMB)** per condividere la videoteca su più dispositivi.
![Condivisione di Windows (SMB)](https://raw.githubusercontent.com/MikeKOD/ingordichannel/master/KOD/rete.jpg)
_Condivisione di Windows (SMB)_

Sempre nelle impostazioni è disponibile un comando per esportarla/importarla sottoforma di archivio Zip
![Esporta Videoteca](https://raw.githubusercontent.com/MikeKOD/ingordichannel/master/KOD/esporta.jpg)
