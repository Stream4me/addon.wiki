Serve, sostanzialmente, a salvare i collegamenti di film e serie TV per poterli vedere successivamente.
Questo è particolarmente utile per le serie TV, per poter tenere traccia delle puntate viste.<br>
Se non hai finito di guardare una puntata (o un film) verrà salvato il punto in cui sei arrivato, indipendentemente dalla fonte (puoi iniziare a guardare da un server e continuare il giorno dopo da un altro).<br> 
E' possibile inoltre [riprodurre automaticamente l'episodio successivo al termine del precedente](https://github.com/stream4me/addon/wiki/Episodio-successivo).

Se l'opzione "Aggiungi la videoteca di S4Me alla libreria di kodi" è stata selezionata, i contenuti aggiunti si sincronizzeranno automaticamente con libreria di Kodi, permettendo quindi di mostrarli sottoforma di widget nel menu principale di Kodi.
Ovviamente si aggiornerà in automatico con  l'uscita di nuovi episodi (se sono serie TV o cartoon).
Puoi modificare quando e se cercare nuovi episodi da impostazioni -> videoteca -> configura videoteca.

## Come aggiungere un contenuto alla videoteca

Esiste un apposito pulsante nel menu contestuale e nella lista dei server (per i film) e in quella delle puntate (per le serie/anime)

<img width="1280" height="667" alt="588498558-8a37564a-9955-4df4-bc85-1004e5f733f7" src="https://github.com/user-attachments/assets/712d40bc-214f-4c7a-8a98-e4905576506e" />

_Menu contestuale (su pc/Mac tasto dx del mouse, su android/iOS tenendo  premuto a lungo sulla voce selezionata e su tvbox con il tasto ok del telecomando)_

<img width="1280" height="667" alt="588498695-a5fb7da3-f605-4ae8-990a-34ff2daf21f8" src="https://github.com/user-attachments/assets/602539b5-97c3-4938-8b8c-eeff80228936" />

_Aggiungi in libreria sezione film/serie tv_

## File salvati
Aggiungendo un contenuto, nella cartella che avete scelto (di default .kodi/userdata/addon_data/plugin.video.s4me/videolibrary/) vengono aggiunti 3 file:

* TITOLOfilmSerie[<canale>].json: racchiude tutte le informazioni del film o serie TV: attori ruolo, link a locandina e fanart, e link al canale da dove è stato trovato.
* TITOLOfilmSerie[<imdb_id>].nfo: sono delle informazioni aggiuntive tra cui: tempo di visione e se il contenuto è stato visto oppure no (per approfondimenti [**Wiki Kodi**](https://kodi.wiki/view/NFO_files))
* TITOLOfilmSerie.strm: contiene il link allo streaming comprensibile a Kodi.

La cartella può essere modificata dalle impostazioni e si può scegliere sia un percorso locale che in rete:find -type f -not -path "./.git/*" -exec sed -i "s/kodiondemand\/media/Stream4me\/media/g" {} \;
* Locale: [Cliccando sul tasto back per android o con il tasto backspace per Windows (Clicca per visualizzare il video)](https://t.me/c/1418256809/82001)
* In rete: è possibile usare una cartella di rete (ad esempio un NAS) usando il comando **CONDIVISIONE DI WINDOWS (SMB)** per condividere la videoteca su più dispositivi.

![Condivisione di Windows (SMB)](https://raw.githubusercontent.com/MikeKOD/ingordichannel/master/KOD/rete.jpg)

Sempre nelle impostazioni è disponibile un comando per esportarla/importarla sottoforma di archivio Zip

<img width="1920" height="1080" alt="esporta_videoteca" src="https://github.com/user-attachments/assets/6c9f67d1-6d64-4a8f-b117-31d6489b5d9c" />
