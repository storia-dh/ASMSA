![Annonatore mappe e carte storiche: dalla lettura del documento alla pubblicazione delle annotazioni]

# Annonatore mappe e carte storiche

**Uno spazio di lavoro per leggere, annotare e condividere il patrimonio cartografico.**

Realizzato da **Giampaolo Salice**  
**DH UNICA - Centro interdipartimentale umanistica digitale**

L’applicativo  mette in relazione la lettura delle fonti con la rappresentazione dei luoghi. Consente di tracciare aree e punti, associarvi nomi e schede descrittive e preparare risultati destinati alla ricerca, alla didattica e alla divulgazione.

Il progetto distingue due contesti: le mappe con coordinate geografiche reali e le carte consultate come immagini. Questa scelta permette di lavorare anche su documenti che non si prestano alla georeferenziazione, conservando il rapporto tra annotazione e fonte originale.

L’applicazione è contenuta in un singolo **index.html`**, con CSS e JavaScript integrati e librerie caricate da CDN. Può essere ospitata su **GitHub Pages** senza compilazione e senza un backend applicativo dedicato.

[Apri l'Annotatore di mappe e carte storiche](https://storia-dh.github.io/ASMSA/tools/geo-annotator/app.html)


## Due percorsi, una pratica di annotazione

![Schema dei percorsi geografico e documentale, con i rispettivi formati di pubblicazione e il progetto JSON comune](assets/readme/percorsi-e-output.png)

| | Mappa georeferenziata | Carta non georeferenziata |
| --- | --- | --- |
| Documento | Cartografia con coordinate reali | Carta storica, planimetria, riproduzione digitale |
| Sorgenti | GeoNode, WMS, WMTS, WFS, GeoJSON e fondi cartografici | Immagini locali JPG, PNG, SVG, WebP |
| Spazio di lavoro | Coordinate geografiche | Coordinate riferite all’immagine, con `L.CRS.Simple` |
| Pubblicazione | Livelli GeoJSON per GeoNode e altri GIS | Pagina HTML interattiva per il web e Drupal |
| Ripresa del lavoro | Progetto completo `.json` | Progetto completo `.json`, con immagine inclusa |

**La modalità immagine non attribuisce coordinate geografiche al documento.** Per trasferire queste annotazioni in un GIS geografico occorre prima georeferenziare la carta e trasformare coerentemente le geometrie.

## Funzioni principali

- **Disegno e revisione:** poligoni irregolari, rettangoli, cerchi e punti; modifica dei vertici, del raggio e della posizione.
- **Schede documentali:** titolo obbligatorio, categoria, note con formattazione Markdown, collegamenti e immagine esterna facoltativa. Una modalità rapida consente di inserire soltanto il nome.
- **Stili personalizzabili:** colore e opacità del riempimento, colore e spessore del bordo.
- **Lettura della fonte:** i nomi compaiono alla selezione della geometria e scompaiono alla chiusura del popup; non restano sovrapposti stabilmente alla carta.
- **Consultazione organizzata:** elenco ricercabile delle annotazioni, centratura sulla struttura selezionata e apertura della relativa scheda.
- **Gestione dei livelli:** aggiunta, visibilità, ordinamento e opacità delle sorgenti cartografiche.
- **Editor e navigazione:** passaggio dall’ambiente di lavoro alla consultazione senza strumenti di modifica.
- **Continuità del lavoro:** salvataggio nel browser, importazione ed esportazione di progetti e dati.

## Un esempio: annotare Tabarka

![Carta di Tabarka con dodici annotazioni ricostruite dai dati del progetto, accompagnata da una spiegazione delle interazioni](assets/readme/esempio-tabarka.png)

L’esempio mostra come edifici, fortificazioni e altri elementi del documento possano diventare accessi a schede di approfondimento. Le **12 annotazioni** mantengono la posizione rispetto all’immagine; la selezione consente di leggere il nome e le informazioni associate.

*L’immagine è una ricostruzione illustrativa ottenuta dalla carta e dalle geometrie del progetto Tabarka fornito durante lo sviluppo; non è una schermata del browser. La riproduzione della fonte mantiene i diritti e le condizioni d’uso originari.*

## Avvio rapido e pubblicazione su GitHub Pages

1. Inserire il file dell’applicazione con il nome **`index.html`** nella radice di un repository GitHub.
2. Aggiungere questo **`README.md`** e la cartella **`assets/readme/`**, mantenendo i percorsi delle immagini.
3. Aprire **Settings → Pages** nel repository.
4. In **Build and deployment**, selezionare **Deploy from a branch**.
5. Scegliere il ramo, ad esempio `main`, e la cartella **`/(root)`**, quindi salvare.
6. Aprire l’indirizzo pubblicato da GitHub Pages.
7. Per una prima prova, scegliere **Carta non georeferenziata**, caricare un’immagine e disegnare un’area.
8. Esportare subito una **copia di lavoro completa `.json`** e verificarne la riapertura con **Importa**.

Per una prova locale tramite un server statico, dalla cartella che contiene `index.html`:

```bash
python3 -m http.server 8000
```

Aprire quindi [http://localhost:8000](http://localhost:8000). Le librerie e i servizi cartografici esterni richiedono una connessione Internet.

## Dalla fonte alla scheda

1. **Scegliere il tipo di documento.** Aprire uno spazio geografico oppure uno spazio immagine. L’applicazione conserva separatamente i due ambienti.
2. **Caricare la fonte.** Selezionare un fondo o un servizio geografico; in alternativa caricare la riproduzione del documento.
3. **Disegnare.** Per un poligono irregolare usare **Disegna area irregolare**, inserire almeno tre vertici e premere **Chiudi poligono**. Evitare lati che si incrociano.
4. **Descrivere.** Compilare il titolo e, se utili, categoria, note e collegamenti. Impostare lo stile e salvare la scheda.
5. **Verificare.** Selezionare la forma, controllare il popup e provare la ricerca nell’elenco delle annotazioni.
6. **Conservare e pubblicare.** Scaricare il progetto modificabile e scegliere separatamente il formato destinato alla pubblicazione.

La modalità di navigazione nasconde i comandi di modifica. È una funzione di presentazione dell’interfaccia, non un sistema di autenticazione o di controllo degli accessi.

## Quale file esportare?

| Formato | Contenuto e destinazione |
| --- | --- |
| **Progetto completo `.json`** | Copia modificabile con annotazioni, stili, configurazione delle sorgenti e immagine locale. Si riapre nell’applicativo mediante **Importa**. È il formato da conservare per continuare il lavoro. |
| **Livelli `.geojson`** | Esportazione della modalità geografica, con geometrie WGS84 e attributi semplici. I dati sono separati per famiglia geometrica: punti, linee e poligoni. Si usano in GeoNode o altri GIS. |
| **Pagina di consultazione `.html`** | Esportazione della modalità immagine: include la carta, le annotazioni, la ricerca e i popup, senza l’editor. Il lettore apre direttamente la pagina pubblicata. |

I cerchi esportati per uso GIS vengono approssimati mediante poligoni. Gli attributi di stile presenti nel GeoJSON **non applicano automaticamente la simbologia in GeoNode**: sul servizio di destinazione occorre configurare uno stile appropriato, ad esempio SLD.

## Collegare GeoNode e servizi cartografici

Nel pannello delle sorgenti scegliere il tipo di servizio e inserire l’indirizzo dell’istanza GeoNode o l’endpoint OGC. La ricerca prova il catalogo pubblico GeoNode e, quando disponibile, il documento **GetCapabilities** del servizio.

Per un WMS aggiunto manualmente servono:

- **URL del servizio**, cioè l’endpoint WMS/OWS esposto dal server;
- **nome tecnico del livello**, generalmente nel formato `workspace:nome_livello`.

La pagina del catalogo, come `/catalogue/#/dataset/732`, e l’identificativo numerico del dataset non sostituiscono questi parametri. Le API pubbliche e gli endpoint possono variare secondo la configurazione dell’istanza.

Se la ricerca non riesce, verificare raggiungibilità, permessi pubblici e configurazione **CORS** del server. Il pannello offre un proxy configurabile: usarlo soltanto se disponibile e attendibile. L’aggiunta diretta di un WMS può funzionare anche quando il catalogo non è leggibile dal browser, purché il server restituisca le immagini richieste.

I fondi geografici disponibili sono OpenStreetMap, Esri Satellite e CartoDB Positron; disponibilità e condizioni d’uso dipendono dai rispettivi fornitori.

## Pubblicare una carta in Drupal

1. In modalità immagine, esportare **Scarica pagina HTML per web / Drupal**.
2. Pubblicare il file su GitHub Pages o in uno spazio web che serva pagine HTML e ne consenta l’incorporamento.
3. In Drupal inserire un `iframe` che punti all’URL pubblico della pagina.

```html
<iframe
  src="https://esempio.org/carte/tabarka.html"
  title="Carta storica di Tabarka annotata"
  width="100%"
  height="760"
  style="border:0"
  loading="lazy"
  allowfullscreen>
</iframe>
```

L’indirizzo è dimostrativo: sostituirlo con quello del file pubblicato. Il formato di testo e l’editor Drupal devono consentire `iframe` e i relativi attributi; potrebbe essere necessario l’intervento di un amministratore. **Non incollare l’intero documento HTML nell’editor dei contenuti:** i filtri possono rimuovere script e impedire la visualizzazione.

La pagina esportata contiene immagine e annotazioni, ma scarica le librerie da CDN: non è un pacchetto completamente offline.

## Conservazione e riservatezza

Il salvataggio automatico usa **localStorage** per annotazioni e configurazione e **IndexedDB** per le immagini. I dati appartengono al browser e all’origine web utilizzati: cancellare i dati del sito, cambiare dispositivo o passare a un altro indirizzo può rendere indisponibile la copia locale.

**Esportare periodicamente il progetto `.json`**, soprattutto prima di aggiornare l’applicazione, cambiare hosting o svuotare il browser. La pagina HTML pubblicata serve alla consultazione; il progetto JSON resta la copia da conservare per le modifiche.

L’app non dispone di un backend collaborativo per l’archiviazione delle annotazioni. Librerie CDN, fondi cartografici, immagini esterne, servizi GeoNode e proxy comportano richieste ai rispettivi fornitori. Prima di pubblicare un’esportazione verificare che testi, immagini e riferimenti contenuti nel file siano destinati alla consultazione pubblica.

## Architettura tecnica

| Componente | Responsabilità |
| --- | --- |
| `MapManager` | Spazi geografico e immagine, fondi e sorgenti cartografiche |
| `GeoNodeConnector` | Ricerca dei servizi, cataloghi e caricamento dei livelli |
| `AnnotationManager` | Geometrie, schede, stili, etichette e popup |
| `StorageManager` | Persistenza locale e conservazione delle immagini |
| `UIManager` | Pannelli, dialoghi, elenchi e comandi |
| `Application` | Coordinamento dello stato e dei flussi di importazione/esportazione |

| Libreria | Versione nel codice documentato | Impiego |
| --- | --- | --- |
| Leaflet | 1.9.4 | Motore cartografico |
| Leaflet-Geoman Free | 2.20.6 | Disegno e modifica |
| Tailwind CSS | 3.4.17 | Componenti e stile dell’interfaccia |
| Lucide | 0.468.0 | Icone |
| DOMPurify | 3.5.0 | Sanificazione dei contenuti |
| Marked | 15.0.12 | Interpretazione del Markdown |

### Ambito e limiti della versione documentata

- Immagini locali: fino a **20 MiB** e **60 milioni di pixel**, compatibilmente con la memoria del dispositivo.
- Importazione GeoJSON: fino a **40 MiB**; limite di **10.000 elementi**. Il formato geografico atteso è WGS84; i dati proiettati vanno prima convertiti. `GeometryCollection` non è supportato.
- Servizi WMTS: griglie globali Web Mercator **EPSG:3857**, origine standard, tessere da 256 o 512 pixel. Per altre griglie usare un WMS compatibile.
- Shapefile, GeoPackage e GeoTIFF non vengono importati direttamente come file locali: occorre prepararli in un GIS o pubblicarli tramite un servizio supportato.
- L’accesso a servizi remoti dipende da rete, CORS, permessi e compatibilità del server. Il supporto dei protocolli non garantisce il funzionamento di ogni endpoint.

Questa documentazione descrive il codice fornito; non costituisce una certificazione di compatibilità con ogni browser o installazione GeoNode.

## Crediti, diritti e riferimenti

**Progetto e realizzazione:** Giampaolo Salice.  
**Affiliazione:** DH UNICA - Centro interdipartimentale umanistica digitale.

Le librerie impiegate mantengono le rispettive licenze. La licenza del codice dell’applicazione deve essere dichiarata dal titolare nel repository: questo README non ne attribuisce una. Carte, riproduzioni, fondi e contenuti annotati mantengono i propri diritti e richiedono attribuzioni e autorizzazioni coerenti con le condizioni delle fonti.

Riferimenti tecnici:

- [Leaflet: mappe e coordinate non geografiche](https://leafletjs.com/examples/crs-simple/crs-simple.html)
- [Leaflet-Geoman: documentazione](https://geoman.io/docs/leaflet/)
- [GeoNode: documentazione](https://docs.geonode.org/)
- [GitHub Pages: configurare la pubblicazione](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Drupal: modulo CKEditor iFrame](https://www.drupal.org/project/ckeditor_iframe)
