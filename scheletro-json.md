# Scheletro file json

Il file .json di ogni canale deve avere queste voci.




	"id": "nome legato al file .py",
	"name": "Nome del canale visualizzato in KOD",
	"language": ["ita"],
	"active": true,
	"adult": false,
	"thumbnail": "",
	"banner": "",
	"categories": ["sezione dove apparirà in kod"],
	"settings": []


ATTENZIONE!!!

se il canale è stato rilasciato per il test deve avere:




	active = true

### Aggiornamento al 5 Settembre 2019
La parte seguente del test, da oggi è inutile.
Però alcuni file canali potrebbero contenerla ancora, segnalate nel test che ci sono voci nel "settings" poi penseranno i dev agli opportuni aggiustamenti da fare.

Grazie!

***
Dopo la voce settings devono esserci queste voci


    {
      "id": "include_in_global_search",
      "type": "bool",
      "label": "Includi in Ricerca Globale",
      "default": true,
      "enabled": true,
      "visible": true
    },
    {
      "id": "include_in_newest_peliculas",
      "type": "bool",
      "label": "Includi in Novità - Film",
      "default": true,
      "enabled": true,
      "visible": true
    },
    {
      "id": "include_in_newest_italiano",
      "type": "bool",
      "label": "Includi in Novità - Italiano",
      "default": true,
      "enabled": true,
      "visible": true
    },
		{
      "id": "checklinks",
      "type": "bool",
      "label": "Verifica se i link esistono",
      "default": false,
      "enabled": true,
      "visible": true
    },
    {
      "id": "checklinks_number",
      "type": "list",
      "label": "Numero di link da verificare",
      "default": 1,
      "enabled": true,
      "visible": "eq(-1,true)",
      "lvalues": [ "5", "10", "15", "20" ]
    },
    {
      "id": "filter_languages",
      "type": "list",
      "label": "Mostra link in lingua...",
      "default": 0,
      "enabled": true,
      "visible": true,
      "lvalues": [
        "No filtrar",
        "Italiano"
      ]
    }
	  ] 
