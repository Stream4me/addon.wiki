# Condividere videoteca/download su più dispositivi

## Occorrente
Un [NAS](https://it.wikipedia.org/wiki/Network_Attached_Storage) o un dispositivo con il quale creare una [condivisione samba](https://www.html.it/articoli/condividere-file-su-linux-e-windows-con-samba/) (che deve rimanere acceso, almeno quando si utilizza kodi su un dispositivo)

## Fasi
* Crea una condivisione di rete oppure utilizza una già esistente<br>
Alcuni modem fanno anche da server Samba, permettendo di attaccare una chiavetta usb / hard disk e di condividerla in rete
* Ripeti per ogni dispositivo:
1) Copia nella cartella in questione tutti i file che trovi nel percorso .kodi/userdata/addon_data/plugin.video.s4me/videolibrary e l'intera cartella .kodi/userdata/addon_data/plugin.video.s4me/downloads<br>
Facoltativo, se si parte da 0 o si vuole deliberatamente perdere le serie salvate e i download si può saltare, ma è assolutamente necessario creare a mano le cartelle
2) Apri kodi e vai in impostazioni -> Elemento -> Libreria -> Gestisci sorgente -> Video -> Aggiungi video
 e aggiungi separatamente le 2 cartelle (CINE e SERIES) che hai copiato (esplora -> convidivione SMB e dovresti trovarla)<br>
 Quando ti chiede che tipo di contenuto contengono scegli Film per CINE e Serie tv per SERIES (date si quando vi chiede se aggiornare le info)
3) Apri S4Me e recati in Impostazioni -> Preferenze -> Videoteca -> Percorso videoteca e seleziona il percorso di rete<br>
Nota: se arrivati alla cartella .kodi non vi fa tornare indietro ancora, premete in pulsante BACK sulla tastiera (o il tasto indietro se siete su cellulare)
4) Sempre nelle impostazioni di S4Me stavolta vai in download e imposta come percorso TUACONDIVISIONE/downloads e come percorso lista download TUACONDIVISIONE/downloads/list
5) aspetta che kodi finisca di recuperare le info dei contenuti e poi riavvia