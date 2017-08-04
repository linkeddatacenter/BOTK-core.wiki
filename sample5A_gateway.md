# sample5A gateway

This gateway processes the file examples/input/sample5.csv file (from an Aberdeen data source) to extract just Local Business.

Only fields related to Bussiness Entities (BE) are extracted. 

This file exports lot of statistics.

The BE can be  duplicated so the resulting rdf data field will contain duplicate data (do not worry, importing in a graph db will automatically join identical information)


> @Miha: prima di partire con lo sviluppo pianifica i nomi utilizzando la [tabella disponibile su google docs](https://docs.google.com/a/e-artspace.com/spreadsheets/d/1Tk9n8rc0zco1N1tkXleVglwmOg1_3WhC_8rEAQjzimA/edit?usp=sharing)
> Comincia a riempire solo i campi che possono essere elaborati da BOTK/Model/LocalBusiness, se esistono già usa come compatibilità ~6.1 o ~6.2. atrimenti usa  ~6.3 per indicare che devono essere creati nella prossima versione.
> Così facendo abbiamo una tabella  alla fine ci troviamo anche una tabella incorporeremo nella documentazione.
