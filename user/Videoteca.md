Serve, sostanzialmente, a salvare i collegamenti di film e serie TV per poterli vedere successivamente. 
Questo è particolarmente utile per le serie TV, per poter tenere traccia delle puntate viste.

Se non hai finito di guardare una puntata (o un film) verrà salvato il punto in cui sei arrivato, indipendentemente dalla fonte (puoi iniziare a guardare da un server e continuare il giorno dopo da un altro).

È possibile inoltre [riprodurre automaticamente l'episodio successivo al termine del precedente](https://github.com/stream4me/addon/wiki/Episodio-successivo).

Se l'opzione **"Aggiungi la videoteca di S4Me alla libreria di kodi"** è stata selezionata, i contenuti aggiunti si sincronizzeranno automaticamente con la libreria di Kodi, permettendo quindi di mostrarli sotto forma di widget nel menu principale. Ovviamente si aggiornerà in automatico con l'uscita di nuovi episodi.

Puoi modificare quando e se cercare nuovi episodi da: 
`Impostazioni` -> `Videoteca` -> `Configura videoteca`.

---

## Come aggiungere un contenuto alla videoteca

Esiste un apposito pulsante nel menu contestuale e nella lista dei server (per i film) e in quella delle puntate (per le serie/anime).

<p align="center">
  <img src="https://github.com/user-attachments/assets/712d40bc-214f-4c7a-8a98-e4905576506e" width="900" alt="Menu contestuale videoteca" />
  <br>
  <em>Menu contestuale (su PC/Mac tasto DX del mouse, su Android/iOS tenendo premuto a lungo, su TV Box con il tasto OK)</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/602539b5-97c3-4938-8b8c-eeff80228936" width="900" alt="Aggiunta in libreria" />
  <br>
  <em>Aggiungi in libreria sezione film/serie tv</em>
</p>

---

## File salvati
Aggiungendo un contenuto, nella cartella scelta (di default `.kodi/userdata/addon_data/plugin.video.s4me/videolibrary/`) vengono creati 3 file:

* **TITOLOfilmSerie[canale].json**: racchiude tutte le informazioni (attori, locandina, fanart e sorgente).
* **TITOLOfilmSerie[imdb_id].nfo**: informazioni aggiuntive come il tempo di visione (per approfondimenti: [Wiki Kodi NFO](https://kodi.wiki/view/NFO_files)).
* **TITOLOfilmSerie.strm**: contiene il link allo streaming leggibile da Kodi.

### Modifica del percorso
La cartella può essere modificata dalle impostazioni e si può scegliere sia un percorso locale che in rete:

* **Locale**: [Guarda il video tutorial per Android/Windows](https://t.me/c/1418256809/82001)
* **In rete**: è possibile usare un NAS tramite protocollo **SMB** per condividere la videoteca su più dispositivi.

<p align="center">
  <img src="https://raw.githubusercontent.com/MikeKOD/ingordichannel/master/KOD/rete.jpg" width="800" alt="Condivisione di Windows (SMB)" />
</p>

Sempre nelle impostazioni è disponibile un comando per esportarla o importarla tramite archivio Zip:

<p align="center">
  <img src="https://github.com/user-attachments/assets/6c9f67d1-6d64-4a8f-b117-31d6489b5d9c" width="900" alt="Esporta videoteca" />
</p>