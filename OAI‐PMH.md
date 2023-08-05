OAI-PMH (Opan Archive Inititative - Protocol for Metadata Harvesting) è un protocollo per la raccolta di metadati esposti da parte di un data provider in modo automatico, standardizzato e comprensibile dalle macchine. 

Il funzionamento del protocollo si basa sulla collaborazione tra le due entità coinvolte nel processo:
* **Data providers**: amministratori dei repositories che espongono i propri metadati in modo strutturato;
* **Service providers**: chi utilizza i metadati raccolti tramite OAI-PMH per la creazione di servizi  

Generalmente gli amministratori dei database espongono i propri dati tramite questo protocollo per permettere la loro indicizzazione da parte di WorldCat, espongono quindi un indirizzo OAI-PMH Endpoint che può essere interrogato da parte di Client OAI-PMH in modo ricorsivo.

Per l’accesso ai metadati OAI-PMH consente diverse tipologie di configurazione dei repositories, per far ciò viene eseguita una distinzione tra tre entità:
* _resource_: per risorsa si intende l’oggetto al quale i metadati sono riferiti. La natura di una risorsa, fisica o digitale, e la sua localizzazione, se archiviata nel repository o in un database esterno, è esclusa dai parametri OAI-PMH;
* _item_: un item è un container che contiene, o genera dinamicamente, metadati, in più formati, relativi ad una singola risorsa. Ogni item viene identificato univocamente tramite un identifier che deve essere unico all’interno del repository in cui è contenuto. Ogni metadato che viene generato da un item viene raccolto da OAI-PMH come record; 
* _record_: un record è un metadato codificato in uno specifico formato; in risposta a una richiesta da parte del protocollo viene restituito un flusso di byte codificato in linguaggio XML;

<p align="center">
  <img src="https://github.com/logo94/Catabot/blob/main/img/oai-digr.png" />
</p>

Avendo a disposizione un indirizzo OAI-PMH Endpoint, un qualsiasi client può eseguire l'interrogazione ed estrarre i metadati senza bisogno di token o credenziali di accesso. Partendo da un indirizzo, Catabot permette di eseguire l'estrazione automatica di metadati descrittivi relativi ai set di record Dublin Core e il loro export all'interno di un file CSV.

Un Endpoint OAI-PMH segue la stessa struttura di un indirizzo URL, è quindi composto da:
* un protocollo: `https://`
* un dominio: `abc.org/`
* un percorso (o path): `oai/`
* un file: `request.php`
* dei parametri: `?verb=ListRecords&metadataPrefix=oai_dc`

Il modulo OAI-PMH si serve della libreria Python `pyoai` che offre gli strumenti per creare un Client OAI-PMH ed eseguire l'interrogazione dell'endpoint senza bisogno di inserirne i parametri manualmente. Il client è infatti preconfigurato per richiedere il set di elementi Dublin Core per ogni record, utilizzando i parametri riportati nell'esempio sopra.

Per eseguire l'interrogazione è quindi sufficiente passare l'URL senza parametri, per l'esempio sopra riportato l'indirizzo da interrogare sarà quindi:
```
https://abc.org/oai/request.php
```
L'opzione di test permette di verificare il popolamento dei singoli campi attraverso una rappresentazione del record in formato JSON, nel caso in cui alcuni campi contengano più valori si potrà impostare l'export affinchè questi vengano aggregati all'interno della stessa colonna oppure se moltiplicare le colonne.


Nel caso in cui il test non generi risultati, provare più combinazioni per individuare l'indirizzo corretto, per esempio:
```
# Provare ad aggiungere/rimuovere gli slash (/) finali
https://abc.org/oai/request.php
https://abc.org/oai/request.php/

# Provare a rimuovere l'estensione
https://abc.org/oai/request

# Provare ad aggiungere/rimuovere i certificati di rete (rimozione di 's' da 'https'):
http://abc.org/oai/request.php

# Una combinazione tra le tre opzioni
http://abc.org/oai/request/
```

Una volta completata l'estrazione verrà generato un file CSV all'interno della cartella:
```
catabot/
  L metadata/
    L OAI/
```
Il file risultante sarà nominato secondo la struttura:

`DATA_DOMINIO_MODULO_STILECSV_metadata.csv`

In cui:
- [DATA] Data e ora di creazione del file
- [DOMINIO] Dominio dell'indirizzo OAI Endpoint
- [MODULO] ogni modulo di Catabot riporta un nome specifico 
- [STILECSV] aggregazione o moltiplicazione delle colonne

