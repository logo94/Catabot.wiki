<p align="center">
  <img src="https://github.com/logo94/catabot/blob/main/img/logo.png" />
</p>


Catabot è un'applicazione desktop scritta in linguaggio Python che permette la configurazione e l'orchestrazione di bot (o scraper) per l'estrazione di specifiche informazioni da pagine web e database.

Catalogare le risorse che circolano sul web può risultare particolarmente oneroso sia per l'enorme mole di risorse da trattare, un singolo sito web può infatti contenere centinaia o migliaia di pagine, sia per la rapidità di aggiornamento dei contenuti. Alcuni sistemi mettono a disposizione un punto di accesso controllato al proprio database in modo da poter ottenere un insieme strutturato di metadati, il più delle volte tuttavia ad essere disponibile è esclusivamente la rappresentazione dei dati all'interno delle pagine web.

Anzichè navigare manualmente pagina per pagina per ottenere informazioni, fornendo un link o una lista di indirizzi URL Catabot è in grado di estrarre determinate informazioni per ogni pagina, quindi ottenere una copia del database che alimenta il sito. Una volta ottenuti i dati questi possono essere copiati all'interno di campi specifici di un file CSV.

Come standard di metadatazione Catabot utilizza come riferimento l'insieme dei 15 elementi descrittivi Dublin Core. Per le specifiche vedere la [sezione dedicata](https://github.com/logo94/Catabot/wiki#specifiche-dublin-core)

Catabot è costituito da moduli che permettono di scegliere tra sistemi diversi di ottenimento dei metadati descrittivi e a cui corrispondono determinate finestre dell'applicazione. I moduli attualmente supportati sono:

* **OAI-PMH**: il protocollo OAI-PMH permette ai gestori dei database di esporre una serie di metadati descrittivi in modo strutturato; avendo a disposizione un OAI Endpoint è quindi possibile ottenere una copia dei dati esposti con un semplice click. 

* **Links**: all'interno di internet una pagina web viene identificata attraverso un indirizzo URL, per poter eseguire l'estrazione dei metadati in massa è quindi necessario innanzitutto procurarsi gli indirizzi URL. Il modulo per l'ottenimento dei link permette di trovare e salvare tutti i link di una pagina o di una sua sezione. La ricerca dei link può essere avviata sia tramite un singolo URL che tramite un URL progressivo (per sezioni con paginazione)

* **Metatags**: chiunque pubblichi contenuti sul web deve seguire una serie di accortezze affinchè le proprie risorse siano visibili ai motori di ricerca, quindi ricercabili. Una pagina HTML è composta da due elementi, un body all'interno del quale è contenuto il codice tornato all'utente; e un header all'interno del quale possono essere riportati dei metatags: Questo modulo permette di sfruttare i dati esposti per i motori di ricerca in modo da ottenere informazioni sul contenuto della pagina

* **HTML**: nel caso in cui una pagina non disponga di un apparato di metatags, per l'ottenimento delle informazioni contenute nella pagina è possibile estrarre il contenuto di specifici elementi HTML, quindi isolare specifiche informazioni e attribuirle a campi specifici. Questo modulo è ottimale per siti come i siti di notizie, e-commerce o semplicemente che comprendono una paginazione.

In questa guida i moduli verranno trattati singolarmente e in modo da spiegarne funzionamento e utilizzo.

Saranno inoltre messi a disposizione dei tutorial prendendo come esempi casi da reali da cui prendere spunto.

## Specifiche Dublin Core
Di seguito si fornisce una descrizione dei 15 elementi Dublin Core utilizzati da Catabot:

> Gli elementi evidenziati coincidono con gli elementi descrittivi elaborati dal Web Archiving Metadata Working Group (WAM) di OCLC, trasversali rispetto ai principali standard di metadatazione (Dublin Core, MARC21, EAD, MODS e Schema.org)

| Elemento | Descrizione |
| --- | --- |
| **Identifier** | Stringa alfanumerica che funge da punto di accesso e identifica univocamente l'[indirizzo](https://it.wikipedia.org/wiki/Indirizzo_IP) di una [risorsa](https://it.wikipedia.org/wiki/Risorsa_informatica). Oltre a riportare URLs (Uniform Resource Locator), PURLs (Permanent Uniform Resource Locator),  URNs (Uniform Resource Name) o URIs (Uniform Resource Identifier); all'interno di questa sezione è possibile riportare una stringa di testo che descriva la funzione dell’indirizzo. |
| **Title** | Il nome con cui è noto un sito Web o una collezione. Un titolo può essere estratto automaticamente tra i metadati raccolti dai crawler, qualora ciò non avvenga è sempre necessario riportare almeno un nome, per le collezioni è possibile riportare come titolo della collezione l’ente o l’istituto di provenienza dei contenuti, il tema della collezione o un particolare evento a cui sono riferite le risorsPrincipali argomenti trattati dal contenuto di una risorsa o di una collezione. Per questa voce è consigliato l’utilizzo di un vocabolario controllato in modo da facilitare l’accesso alla risorsa e evitando di creare doppioni. Per i termini che riflettono il tipo di contenuto, ad esempio "Sito web", "blog" o "pagina Facebook" utilizzare la sezione Genre / Forme. In questa sezione è possibile riportare le eventuali varianti del nome. Ulteriori informazioni sono da riportare nella sezione Description onde evitare ridondanze o stringhe eccessivamente lunghe. |
| **Creator** | Un'organizzazione o una persona principalmente responsabile della creazione del contenuto intellettuale di un sito Web o di una raccolta. Includere questo elemento solo quando sicuri che il nome indicato detenga effettivamente la proprietà intellettuale del contenuto; in caso di incertezza usare la sezione ‘Contributor’. Nota: il software o l’applicazione utilizzati per gestire il contenuto archiviato (come Archive-It, Facebook o Twitter) non vanno riportati in questa sezione in quanto non titolari della proprietà intellettuale dei contenuti. |
| Publisher | Entità responsabile della messa a disposizione della risorsa |
| **Contributor** | Organizzazione o persona secondariamente responsabile del contenuto di un sito Web o di una collezione. Fare attenzione a non replicare entità già presenti all'interno della sezione ‘Creator’ |
| **Date** | Una singola data o un intervallo di tempo associati ad un evento incluso nel ciclo di vita di un sito Web o di una collezione. Assicurarsi di rendere comprensibile il dato a cui la data fa riferimento (data di harvesting, data di creazione, data del copyright, data di fine attività di un sito, ecc.) |
| **Type** | Termine che specifichi il tipo di contenuto della risorsa o di una collezione. Per una terminologia coerente si consiglia di utilizzare un vocabolario controllato. |
| Format | Formato del file, dell'oggetto fisico o dimesione della risorsa. Si consiglia l'utilizzo di maiuscole (PDF, HTML, PNG) |
| Source | Una risorsa collegata da cui deriva la risorsa descritta. Per esempio l'homepage di un sito web |
| **Language** | Indicazione della lingua del contenuto, se ce n’è più di una indicare le più rilevanti. Per l’indicazione delle lingue si consiglia di fare riferimento allo standard ISO 639 in modo da rendere l’informazione leggibile dalla macchina velocizzando i processi di indicizzazione e ricerca. |
| **Relation** | Utilizzato per esprimere una relazione completa o parziale tra una risorsa e la raccolta o il sottogruppo a cui appartiene.  Quando si descrive un singolo sito che fa parte di una collezione includere il titolo e l’URL della collezione per fornire il contesto di riferimento del sito. |
| Coverage | Contesto spaziale o temporale della risorsa come le coordinate geografiche un range di date o una giurisdizione. Utilizzare dove possibile temini controllati, è possibile attingere al Getty Thesaurus of Geographic Names [[TGN](https://www.getty.edu/research/tools/vocabulary/tgn/index.html)]. |
| **Rights** | Definizione delle condizioni di utilizzo della risorsa concesse dal proprietario/creatore del contenuto. In questa sezione vanno riportati due distinti tipi di informazioni: condizioni di utilizzo che limitano l'accesso dell'utente al contenuto archiviato e le informazioni relative al titolare del copyright.  |
| **Description** | Una o più note che spiegano il contenuto, il contesto e altri aspetti di un sito Web o di una collezione. In questa sezione è possibile offrire una descrizione testuale accurata della risorsa che comprenda i motivi della raccolta, la posizione della risorsa all’interno del sito web, l’organizzazione o la persona che ha prodotto i contenuti, ecc. |
| **Subject** | Principali argomenti trattati dal contenuto di una risorsa o di una collezione. Per questa voce è consigliato l’utilizzo di un vocabolario controllato in modo da facilitare l’accesso alla risorsa e evitando di creare doppioni. Per i termini che riflettono il tipo di contenuto, ad esempio "Sito web", "blog" o "pagina Facebook" utilizzare la sezione `Type`|



Per soddisfare tutti gli elementi minimi elaborati dal WAM è possibile aggiungere manualmente ulteriori colonne al file CSV per i restanti elementi non inclusi nella precedente lista:


| Elemento | Descrizione |
| --- | --- |
| **Collector** | L'organizzazione responsabile della cura e della gestione di un sito Web o di una raccolta. Per gestione di intende  la selezione dei contenuti, la creazione di metadati e lo svolgimento delle altre attività associate alla "proprietà" di una risorsa. Esempio: Archive-it riporta all'interno di questa sezione il nome dell'istituzione partner o della sua subunità che ha selezionato e gestisce il contenuto. |
| **Extent** | Indicazione sulla dimensione del contenuto o della collezione, può essere espressa come il numero di siti web, la quantità di dati archiviati (in megabyte, gigabyte o un'altra misura) o il numero di file raccolti. Se si utilizza il numero di documenti presenti nella collezione tenere conto che le collezioni sono in continuo aggiornamento ed un eventuale cambiamento richiederebbe il continuo aggiornamento della sezione. |
| **Source of description** | Informazioni sulla raccolta o la creazione di tutti o di una parte dei metadati stessi, come le fonte originale della descrizione o la data. Qualora la descrizione sia stata desunta segnalarlo. |
| **Genre/Form** | Coincide con l'elemento Dublin Core `Type` |

