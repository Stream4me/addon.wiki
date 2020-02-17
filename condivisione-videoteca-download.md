# Condividere videoteca/download sia di Kodi che di KoD su più dispositivi

## Occorrente
1) Un [NAS](https://it.wikipedia.org/wiki/Network_Attached_Storage) o un dispositivo con il quale creare una [condivisione samba](https://www.html.it/articoli/condividere-file-su-linux-e-windows-con-samba/) (che deve rimanere acceso, almeno quando si utilizza kodi su un dispositivo)

## Fasi
* Crea una condivisione di rete oppure utilizza una già esistente<br>
Alcuni modem fanno anche da server Samba, permettendo di attaccare una chiavetta usb / hard disk e di condividerla in rete
* Ripeti per ogni dispositivo:
1) Copia nella cartella in questione tutti i file che trovi nel percorso .kodi/Userdata/addon_data/plugin.video.kod/videolibrary e l'intera cartella .kodi/Userdata/addon_data/plugin.video.kod/downloads
Facoltativo, se si parte da 0 o si vuole deliberatamente perdere le serie salvate e i download si può saltare, ma è assolutamente necessario creare a mano le cartelle
2) Apri kodi e vai in impostazioni -> Elemento -> Libreria -> Gestisci sorgente -> Video -> Aggiungi video
 e aggiungi separatamente le 2 cartelle (CINE e SERIES) che hai copiato<br>
 Quando ti chiede che tipo di contenuto contengono scegli Film per CINE e Serie tv per SERIES
3) Apri KoD e recati in Impostazioni -> Preferenze -> Videoteca -> Percorso videoteca e selezionate il percorso di rete<br>
4) Sempre nelle impostazioni di KoD stavolta vai in download e imposta come percorso TUACONDIVISIONE/downloads e come percorso lista download TUACONDIVISIONE/downloads/list
