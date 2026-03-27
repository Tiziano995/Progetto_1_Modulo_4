Progetto 1 - Classificazione Immagini con VGG16 (ImageNet)
Questo progetto e' stato sviluppato per il Progetto 1 del Modulo 4 del corso Epicode. L'obiettivo principale e' eseguire una classificazione di immagini tramite transfer learning utilizzando il modello pre-addestrato VGG16 su ImageNet.

==================================================================================================================================
Scenario del progetto
==================================================================================================================================
Il notebook carica un'immagine da URL, la preprocessa nel formato richiesto da VGG16 e restituisce le top-5 predizioni con le rispettive probabilita'.

Il flusso del progetto e' diviso in quattro step:
1. Caricamento modello VGG16 pre-addestrato
2. Download e preprocess dell'immagine
3. Inferenza del modello
4. Visualizzazione e stampa dei risultati

==================================================================================================================================
Struttura del progetto
==================================================================================================================================
Progetto_1_Modulo_4
    ├── Progetto_1_Modulo_4.ipynb   # Notebook principale del progetto
    └── README.md                   # Documentazione del progetto

==================================================================================================================================
Descrizione dettagliata delle sezioni
==================================================================================================================================

==================================================================================================================================
## Sezione 1: Importazioni e Setup
Obiettivo: preparare librerie e componenti necessari per la classificazione.
==================================================================================================================================

Librerie principali utilizzate:
- TensorFlow / Keras (VGG16, preprocess_input, decode_predictions)
- NumPy
- Requests
- Pillow (PIL)
- Matplotlib

Risultato: ambiente pronto per l'inferenza con VGG16.

==================================================================================================================================
## Sezione 2: Configurazione
Obiettivo: impostare l'URL dell'immagine da classificare.
==================================================================================================================================

- Definizione della variabile IMMAGINE_URL
- Verifica rapida tramite stampa URL

Nota importante:
- Usare un link diretto all'immagine (es. images.unsplash.com o file .jpg/.png)
- Evitare URL di pagina web (es. unsplash.com/foto/...), che possono causare errori in fase di download/apertura con PIL

==================================================================================================================================
## Sezione 3: Definizione delle Funzioni
Obiettivo: modularizzare caricamento modello, preprocess e classificazione.
==================================================================================================================================

Funzioni implementate:
- carica_modello_vgg()
  - Carica VGG16 con pesi ImageNet (include_top=True)
- ottieni_e_processa_immagine(url)
  - Esegue requests.get con timeout
  - Controlla eventuali errori HTTP
  - Converte l'immagine in RGB
  - Ridimensiona a 224x224
  - Applica preprocess_input specifico per VGG16
- classifica_immagine(model, processed_image)
  - Esegue model.predict
  - Decodifica le top-5 classi con decode_predictions

Risultato: pipeline riutilizzabile e leggibile.

==================================================================================================================================
## Sezione 4: Esecuzione (Main)
Obiettivo: orchestrare la pipeline completa e mostrare l'output.
==================================================================================================================================

Passaggi eseguiti:
- Caricamento del modello
- Download + preprocess dell'immagine
- Predizione top-5
- Stampa classi e probabilita'
- Visualizzazione immagine con Matplotlib

Risultato: classificazione completa su singola immagine da URL.

==================================================================================================================================
Guida all'Esecuzione
==================================================================================================================================
1. Requisiti di sistema
- Python 3.10+
- Jupyter Notebook o VS Code con estensione Jupyter

2. Installazione dipendenze
Eseguire nel virtual environment:
pip install tensorflow numpy requests pillow matplotlib jupyter

3. Avvio notebook
jupyter notebook

Aprire:
Progetto_1_Modulo_4.ipynb

Eseguire le celle in ordine sequenziale dall'alto verso il basso.

==================================================================================================================================
Risultati ottenuti
==================================================================================================================================
| Sezione                                | Output                                              | Dettaglio                                            |
|----------------------------------------|-----------------------------------------------------|------------------------------------------------------|
| 1                                      | Setup ambiente                                      | Import librerie e componenti VGG16                  |
| 2                                      | Configurazione input                                | URL immagine impostato                               |
| 3                                      | Pipeline di inferenza                               | Funzioni per load/preprocess/predict                 |
| 4                                      | Predizioni Top-5 + visualizzazione                  | Classi ImageNet con probabilita' + immagine mostrata |

==================================================================================================================================
Note tecniche
- VGG16 richiede input 224x224 e preprocess_input dedicato (conversione interna RGB/BGR + normalizzazione secondo ImageNet)
- Il primo caricamento del modello puo' richiedere tempo per il download dei pesi
- La classificazione dipende dalla qualita' dell'immagine e dalla coerenza con le classi ImageNet
- In caso di errore URL, verificare che il Content-Type restituito sia image/*

Tecnologie utilizzate
| Tecnologia               | Utilizzo                                           |
|--------------------------|----------------------------------------------------|
| TensorFlow / Keras       | Modello VGG16, preprocess, decode predizioni       |
| NumPy                    | Gestione array e batch input                       |
| Requests                 | Download immagine da URL                           |
| Pillow (PIL)             | Apertura e conversione immagine                    |
| Matplotlib               | Visualizzazione dell'immagine                       |
| Jupyter Notebook         | Sviluppo e presentazione del progetto              |

==================================================================================================================================

Progetto svolto da: Tiziano Russo
Corso: Master in Python, AI & Machine Learning