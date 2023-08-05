<p align="center">
  <img src="https://github.com/logo94/catabot/blob/main/img/logo.png" />
</p>


Catabot è un'applicazione desktop scritta in linguaggio Python che permette la configurazione e l'orchestrazione di bot (o scraper) per l'estrazione di specifiche informazioni da pagine web e database.

Catalogare le risorse che circolano sul web può risultare particolarmente oneroso sia per l'enorme mole di risorse da trattare, un singolo sito web può infatti contenere centinaia o migliaia di pagine, sia per la rapidità di aggiornamento dei contenuti. Alcuni sistemi mettono a disposizione un punto di accesso controllato al proprio database in modo da poter ottenere un insieme strutturato di metadati, il più delle volte tuttavia ad essere disponibile è esclusivamente la rappresentazione dei dati all'interno delle pagine web.

Anzichè navigare manualmente pagina per pagina per ottenere informazioni, fornendo un link o una lista di indirizzi URL Catabot è in grado di estrarre determinate informazioni per ogni pagina, quindi ottenere una copia del database che alimenta il sito. Una volta ottenuti i dati questi possono essere copiati all'interno di campi specifici di un file CSV.

Come standard di metadatazione Catabot utilizza come riferimento l'insieme dei 15 elementi descrittivi elaborati dal Web Archiving Metadata Working Group (WAM) di OCLC, espressi secondo lo standard Dublin Core e trasversali rispetto ai principali standard di metadatazione (Dublin Core, MARC21, EAD, MODS e Schema.org).

Catabot è costituito da moduli che permettono di scegliere tra sistemi diversi di ottenimento dei metadati descrittivi e a cui corrispondono determinate finestre dell'applicazione. I moduli attualmente supportati sono:

* **OAI-PMH**: il protocollo OAI-PMH permette ai gestori dei database di esporre una serie di metadati descrittivi in modo strutturato; avendo a disposizione un OAI Endpoint è quindi possibile ottenere una copia dei dati esposti con un semplice click. 

* **Links**: all'interno di internet una pagina web viene identificata attraverso un indirizzo URL, per poter eseguire l'estrazione dei metadati in massa è quindi necessario innanzitutto procurarsi gli indirizzi URL. Il modulo per l'ottenimento dei link permette di trovare e salvare tutti i link di una pagina o di una sua sezione. La ricerca dei link può essere avviata sia tramite un singolo URL che tramite un URL progressivo (per sezioni con paginazione)

* **Metatags**: chiunque pubblichi contenuti sul web deve seguire una serie di accortezze affinchè le proprie risorse siano visibili ai motori di ricerca, quindi ricercabili. Una pagina HTML è composta da due elementi, un body all'interno del quale è contenuto il codice tornato all'utente; e un header all'interno del quale possono essere riportati dei metatags: Questo modulo permette di sfruttare i dati esposti per i motori di ricerca in modo da ottenere informazioni sul contenuto della pagina

* **HTML**: nel caso in cui una pagina non disponga di un apparato di metatags, per l'ottenimento delle informazioni contenute nella pagina è possibile estrarre il contenuto di specifici elementi HTML, quindi isolare specifiche informazioni e attribuirle a campi specifici. Questo modulo è ottimale per siti come i siti di notizie, e-commerce o semplicemente che comprendono una paginazione.

In questa guida i moduli verranno trattati singolarmente e in modo da spiegarne funzionamento e utilizzo.

Saranno inoltre messi a disposizione dei tutorial prendendo come esempi casi da reali da cui prendere spunto.

Per chiedere supporto o funzionalità specifiche scrivere all'indirizzo _lorenzo.gobbo@hotmail.it_
