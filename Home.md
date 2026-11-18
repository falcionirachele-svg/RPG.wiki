# Wiki del prgetto: L'ARENA DEI GUARDIANI

In questa documentazione è descritta l'architettura software del gioco, le scelte progettuali adottate e i meccanismi che garantiscono la manutenibilità e l'estendibilità del codice.

## Funzionalità implementate

* Selezione della Classe: Il giocatore può avviare la partita scegliendo tra tre classi iniziali (Guerriero, Mago, Ladro), ognuna con statistiche uniche.

* Generazione Avversari: Il sistema seleziona casualmente un nemico il cui livello è bilanciato rispetto a quello del giocatore.

* Sistema di Combattimento a Turni: Tramite la GUI, il giocatore può scegliere la propria strategia, alternando l'uso di mosse offensive specifiche per la propria classe e l'uso dello scudo (difesa).

* Gestione della Salute e Fine Partita: Aggiornamento in tempo reale degli HP (Punti Vita) di giocatore e nemico sulla UI fino all'esaurimento della salute di uno dei due contendenti.

* Storico delle Partite: Un registro accessibile dal menu principale che tiene traccia dei combattimenti precedenti (nome e personaggio scelto, con livello raggiunto), permettendo al giocatore di riprendere le sfide precedenti.

## Responsabilità individuate

Il sistema è stato diviso in componenti con responsabilità ben distinte e separate, seguendo il pattern architetturale MVC:

### Model
Nel model ho inserito la parte dati e la logica principale dell'applicazione.
 
Le _Entità_ : 

* GameCharacter: Classe astratta che contiene _i dati e le logiche di dominio_, condivise del player e del nemico, utile per il polimorfismo nelle battaglie. Unica tabella dove vengono salvati entrambi, distinti da una colonna per il sottotipo (dtype).

| Nome Campo | Tipo Dato | Descrizione |
| :--- | :--- | :--- |
| `id` | `Long` | Chiave primaria, identificatore univoco. |
| `name` | `String` | Nome del personaggio. |
| `hp` | `Int` | Vita corrente del personaggio. |
| `maxHp`| `Int` | Punti vita massimi calcolati. |
| `moves`| `List<Move>` | Mosse del personaggio. |
| `shields`| `Int` | Numero di scudi a disposizione del personaggio. |
| `attack`| `Int` | Potenza di attacco del personaggio. |
| `level` | `Int` | Livello di esperienza attuale. |

* Enemy: Sottoclasse di GameCharacter.

* Player: Sottoclasse di GameCharacter, possiede un solo campo in più rispetto all'Enemy. Il type (String), che indica il tipo di giocatore scelto (mago, ladro o guerriero).

* Move: Classe che contiene _i dati e la logica di dominio_ di una singola mossa.

| Nome Campo | Tipo Dato | Descrizione |
| :--- | :--- | :--- |
| `id` | `Long` | Chiave primaria, identificatore univoco. |
| `name` | `String` | Nome della mossa. |
| `power` | `Int` | Potenza della mossa. |
| `accuracy`| `Int` | Probabilità di colpire il nemico. |

La _Logica_ :

* Battle: Gestisce _le regole del singolo scontro_. Applica matematicamente i danni delle mosse, scala l'uso degli scudi e verifica le condizioni di fine partita controllando se i punti vita di uno dei due GameCharacter arrivano a zero.

* GameService: Funge da Service Layer (livello di servizio) per l'intera applicazione. Ha la responsabilità di _astrarre l'accesso ai dati_: recupera e salva le informazioni sul database tramite i Repository e le elabora per fornirle pronte all'uso ai Controller. Si occupa dell'avvio di una nuova battaglia o della ripresa di una vecchia, e ne gestisce la fine.

* BattleResult: DTO per incapsulare in modo pulito l'esito finale di una battaglia, per poi comunicarlo a ResultController senza esporre logiche interne.

* AttackResult: record/DTO per incapsulare il risultato di un'attacco, usato per ottenere gli esiti di ogni attacco da mostrare durante un turno di battaglia.

### View: 

La gestione dell'interfaccia utente avviene attraverso:

* File FXML: Combattimento.fxml, Risultato.fxml, SchermataFinale.fxml, SchermataIniziale.fxml

* style.css: foglio di stile per garantire un aspetto grafico omogeneo alle varie schermate.

* File immagini

* SceneManager: Classe che _collega la UI ai controller_, consentendo il passaggio a altre schermate.

* Sprites: Classe che _carica gli sprite_ dei personaggi, sfruttando il nome dei nemici o il tipo del personaggio per recuperare la corretta immagine.

### Controller: 

Un controller per ogni schermata:

* MenuController: Controller del menu iniziale, per avviare una nuova partita, caricarne una o uscire dal gioco.

* BattleController: Controller della battaglia, l'utente può selezionare una mossa o lo scudo, proietta i risultati di ogni attacco.

* ResultController: Controller per la schermata dei risultati dello scontro, mostra le info del BattleResult e in caso di vittoria ti permettere di proseguire altrimenti solo di tornare al Menu.

* EndController: Controller per la schermata di fine gioco (quando finiscono i nemici da affrontare).

### Persistenza: 

* Repository: Classe astratta che contiene i metodi comuni dei vari repository, in particolare i metodi che necessitano delle transazioni per modificare il db.

* JPAUtil: Classe di utilità per la configurazione di JPA. Ha il compito cruciale di istanziare l'EntityManagerFactory una singola volta all'avvio dell'applicazione e di garantirne la chiusura sicura al termine. Fornisce inoltre i metodi per generare singole istanze di EntityManager, richiamate dalle classi Repository per incapsulare e gestire in sicurezza le singole transazioni verso il database.

* EnemyRepo, PlayerRepo, MoveRepo: Repository delle diverse entità.

* DataInitializer: Classe che si occupa di _popolare il db al primo avvio_ dell'app con i dati del file json.

* EnemyData, GameData, MoveData, PlayerData: record/DTO utilizzati per la deserializzazione json nel DataInitializer, contenitori temporanei usati per salvare i dati come entità a db. 

* data.json: File json che contiene le informazioni iniziali per avviare il gioco (nemici, mosse e tipologie di personaggi).

* persistence.xml: File di configurazione della persistenza.

## Estendibilità

* Nuova classe personaggio: implementando una nuova sottoclasse di GameCharacter e aggiungendo una nuova riga nel json.

* Nuova mossa/nemico: si possono creare nuovi nemici e nuove mosse aggiungendoli al file json, rispettando il formato usato.

* Nuova schermata: inserendo un nuovo file fxml con l'apposito controller e il metodo su SceneManager.

## Dichiarazione sull'uso di strumenti di intelligenza artificiale

#### Google Gemini

Utilizzato per:
- **Comprensione di concetti teorici**: chiarimento di logiche di programmazione e concetti non ancora consolidati;
- **Debugging**: analisi di errori di compilazione ed esecuzione;
- **Generazione di codice**: stesura di specifiche sezioni a partire da prompt mirati (es. metodi di repository).

#### GitHub Copilot

Utilizzato per:
- **Supporto logico**: alternative implementative nei momenti di difficoltà nella scrittura manuale del codice.

### Modalità di impiego e controllo personale

Ogni blocco di codice suggerito dall'AI è stato:
1. **Letto e compreso** integralmente prima dell'accettazione;
2. **Adattato** alle convenzioni e all'architettura del progetto (nomi, stile, pattern);

L'AI è stata impiegata esclusivamente come strumento di supporto: le decisioni progettuali sono state prese dalla sottoscritta.
