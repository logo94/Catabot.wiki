All'interno di internet una risorsa digitale viene identificata in modo univoco attraverso un indirizzo URL (Uniform Resource Locator), se un utente vuole trovare una risorsa specifica dovrà innanzitutto scoprire l'indirizzo URL del web server che la ospita, scoprire il nome della singola risorsa quindi interrogare il web server per ottenerne una copia.

La scoperta degli indirizzi URL può avvenire principalmente in 3 modi:
- L'indirizzo è noto in partenza
- L'indirizzo viene trovato e tornato dai motori di ricerca
- L'indirizzo è contenuto all'interno di un'altra pagina, interna o esterna al sito di cui fa parte

Che l'attività di estrazione di informazioni dalle pagine web sia eseguita manualmente o automaticamente, il punto di partenza per la ricerca deve essere necessariamente un indirizzo URL.

La raccolta degli indirizzi URL di un sito permette innanzitutto di definirne la dimensione, le tipologie di contenuto e la gerarchia tra le pagine. Una volta ottenuti tutti i link di un sito sarà poi possibile iterare tra tutti le pagine e all'occorrenza estrarre in modo automatico informazioni specifiche (attività delegata i moduli `Metatags` e `HTML`).

I siti web si possono dividere principlamente in due categorie: siti web statici e siti web dinamici.

### Siti web statici
Una pagina web può essere considerata come un contenitore di risorse digitali di tipologia e formato diversi che viene esposta tramite un web server e può essere richiesta e interpretata tramite un web browser. Una pagina web può essere popolata di informazioni in modi diversi: sono considerate pagine statiche quelle pagine i cui contenuti sono stati inseriri manualmente dal creatore o manutentore del sito o che più in generale contengono nativamente le informazioni all'interno del codice HTML. All'interno di questa tipologia rientrano i siti web particolarmente datati oppure pagine di corredo come pagine di informazioni.

Per questa tipologia di siti Catabot permette di estrarre, partendo da una singola pagina, tutti i link interni o esterni al dominio della pagina ed eventualmente raccogliere anche il secondo livello di link, quindi tutti gli indirizzi contenuti in ogni pagina riportata nella pagina di partenza. 

Supponiamo per esempio di avere un sito web in cui è presente una homepage che rimandi a tutte le pagine del sito:
```
http://abc.org/index.html
  L http://abc.org/about.html
    L http://abc.org/about/vision.pdf
    L http://abc.org/about/staff.png
    L http://cde.it/about/building.html
    L https://www.google.com/maps/place
  L http://abc.org/contacts.html
    L http://abc.org/contacts/president_CV.pdf
    L https://www.linkedin.com/
  L http://abc.org/events.html
    L http://abc.org/events/locandina.png
    L https://www.facebook.com/
    L https://www.instagram.com/
  L http://github.com/
```
Raccogliendo il primo livello di link otterremo esclusivamente il primo ramo di link, quindi:
```
http://abc.org/index.html
http://abc.org/about.html
http://abc.org/events.html
http://github.com/
```
Selezionando l'opzione `Solo link interni` si otterrà esclusivamente i link che rientrano all'interno dello stesso dominio rispetto all'URL di partenza, in questo caso abc.org. Il risultato porterà quindi ad una lista di dimensioni ridotte:
```
http://abc.org/index.html
http://abc.org/about.html
http://abc.org/events.html
```
Nel caso in cui si desideri ottenere anche il secondo livello di link, quindi tutti i link contenuti nelle pagine collegate alla homepage, selezionando l'opzione `Pagina + link II livello` si otterrà una lista di tutti i link del sito d'esempio:
```
http://abc.org/index.html
http://abc.org/about.html
http://abc.org/about/vision.pdf
http://abc.org/about/staff.png
http://cde.it/about/building.html
https://www.google.com/maps/place
http://abc.org/contacts.html
http://abc.org/contacts/president_CV.pdf
https://www.linkedin.com/
http://abc.org/events.html
http://abc.org/events/locandina.png
https://www.facebook.com/
https://www.instagram.com/
http://github.com/
```
Anche in questo caso è possibile filtrare i risultati affinchè vengano tornati solo i link interni al sito.

Nel caso in cui ci sia un ulteriore livello di link, come per esempio:
```
http://abc.org/index.html
  L http://abc.org/about.html
    L http://abc.org/about/vision.pdf
    L http://abc.org/about/staff.png
    L http://cde.it/about/building.html
      L http://cde.it/about/building.png
    L https://www.google.com/maps/place
```

Facendo partire la ricerca dalla homepage non si otterrà l'inidirizzo `http://cde.it/about/building.png`, in questi casi sarà possibile partire direttamente dal secondo o dal terzo livello di link e unire successivamente i file CSV risultanti.


### Siti web dinamici
Per siti web dinamici si intendono tutti questi siti o sezioni di siti che vengono popolate tramite interrogazione di un database. Quando una pagina web contiene, per esempio, una lista di articoli o di risorse oppure, più semplicemente una paginazione, vuol dire che le informazioni non sono riportate nativamente nel codice HTML ma vengono aggiunte automaticamente interrogando un database una volta caricata la pagina. Rientrano in questa categoria i siti di notizie, i siti stile e-commerce, i social-network e i siti prodotti tramite CMS. 

Per questa tipologia di siti un approccio come quello precedente finirebbe per richiedere un lunghissimo tempo di elaborazione in quanto per ogni pagina verrebbero estratti e interrogati tutti i link della paginazione, ripetendo la stessa operazione anche per le pagine già processate. Per ottimizzare i tempi di recupero dei link e per eseguire una ricerca mirata a, per esempio, tutti i link di tutti gli articoli di un sito di notizie, è possibile utilizzare come punto di partenza per la raccolta un URL progressivo.

Supponiamo per esempio di avere una sezione dinamica 'News' all'interno di un sito statico. 

```
http://abc.org/index.html
  L http://abc.org/about.html
    L http://abc.org/about/vision.pdf
    L http://abc.org/about/staff.png
    L http://cde.it/about/building.html
    L https://www.google.com/maps/place
  L http://abc.org/contacts.html
    L http://abc.org/contacts/president_CV.pdf
    L https://www.linkedin.com/
  L http://abc.org/events.html
    L http://abc.org/events/locandina.png
    L https://www.facebook.com/
    L https://www.instagram.com/
  L http://abc.org/news/page_1.html
    L http://abc.org/news/article_1.html
    L http://abc.org/news/article_2.html
    L http://abc.org/news/article_3.html
    L http://abc.org/news/article_4.html
    L http://abc.org/news/page_2.html
      L http://abc.org/news/article_5.html
      L http://abc.org/news/article_6.html
      L http://abc.org/news/article_7.html
      L http://abc.org/news/article_8.html
      L http://abc.org/news/page_1.html
  L http://github.com/
```

Per raccogliere i link del sito sarà possibile avviare la ricerca dalla homepage in modo da ottenere gli URL delle pagine statiche; in questo caso verranno raccolti solo i link contenuti all'interno della prima pagina della sezione 'news':
```
http://abc.org/news/page_1.html
http://abc.org/news/article_1.html
http://abc.org/news/article_2.html
http://abc.org/news/article_3.html
http://abc.org/news/article_4.html
http://abc.org/news/page_2.html
```
Per gestire questo tipo di situazioni senza dover ripetere la ricerca ogni due pagine, è possibile comporre un URL in modo tale da passare dal primo all'ultimo numero di paginazione, quindi raccogliere tutti i link degli articoli di un'intera sezione senza sprecare tempo e risorse computazionali.

La composizione di un URL progressivo per la sezione news sarà, per esempio:
* Inizio URL: 'http://abc.org/news/page_'
* Da: 1
* A: 2
* Fine URL: .html

Catabot eseguirà quindi l'estrazione di tutti i link o solo dei link interni per gli indirizzi:
```
http://abc.org/news/page_1.html
http://abc.org/news/page_2.html
```
Il risultato dell'estrazione sarà quindi:

```
http://abc.org/news/article_1.html
http://abc.org/news/article_2.html
http://abc.org/news/article_3.html
http://abc.org/news/article_4.html
http://abc.org/news/page_2.html
http://abc.org/news/article_5.html
http://abc.org/news/article_6.html
http://abc.org/news/article_7.html
http://abc.org/news/article_8.html
```

Il foglio CSV risultante potrà essere bonificato in modo eliminare i link superflui e ottenere una lista di link mirati.

Per quanto possa essere 'parlante', un link tende a offrire informazioni sulla sua posizione all'interno del web server in cui risiede piuttosto che a informazioni sul contenuto della pagina che rappresenta. Per organizzare e rendere ricercabili singole pagine di cui non si conosce a priori l'indirizzo è necessario arricchire l'indirizzo URL di metadati descrittivi: a questo fine Catabot mette a disposizione i moduli `Metatags` e `HTML`.