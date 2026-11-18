# Wiki del prgetto: L'ARENA DEI GUARDIANI

In questa documentazione è descritta l'architettura software del gioco, le scelte progettuali adottate e i meccanismi che garantiscono la manutenibilità e l'estendibilità del codice.

## Funzionalità implementate

* Selezione della Classe: Il giocatore può avviare la partita scegliendo tra tre classi iniziali (Guerriero, Mago, Ladro), ognuna con statistiche uniche.

* Generazione Avversari: Il sistema genera automaticamente un nemico il cui livello è bilanciato rispetto a quello del giocatore.

* Sistema di Combattimento a Turni: Tramite la GUI, il giocatore può scegliere la propria strategia, alternando l'uso di mosse offensive specifiche per la propria classe e l'uso dello scudo (difesa).

* Gestione della Salute e Fine Partita: Aggiornamento in tempo reale degli HP (Punti Vita) di giocatore e nemico sulla UI fino all'esaurimento della salute di uno dei due contendenti.

* Storico delle Partite: Un registro accessibile dal menu principale che tiene traccia dei combattimenti precedenti (nome e personaggio scelto, con livello raggiunto), permettendo al giocatore di riprendere le sfide precedenti.

## Responsabilità individuate:

Il sistema è stato diviso in componenti con responsabilità ben distinte e separate, seguendo il pattern architetturale MVC:

### Model
Nel model ho inserito la parte dati e la logica principale dell'applicazione.
 
Le _Entità_ : 

* GameCharacter: Classe astratta che contiene le logiche condivise del player e del nemico, utile per il polimorfismo nelle battaglie. Unica tabella dove vengono salvati entrambi, distinti da una colonna per il sottotipo (dtype).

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

* Move: Classe che rappresenta una singola mossa.

| Nome Campo | Tipo Dato | Descrizione |
| :--- | :--- | :--- |
| `id` | `Long` | Chiave primaria, identificatore univoco. |
| `name` | `String` | Nome della mossa. |
| `power` | `Int` | Potenza della mossa. |
| `accuracy`| `Int` | Probabilità di colpire il nemico. |

La _Logica_ :

* Battle: Gestisce le regole di dominio e lo stato del singolo scontro. Applica matematicamente i danni delle mosse, scala l'uso degli scudi e verifica le condizioni di fine partita controllando se i punti vita di uno dei due GameCharacter arrivano a zero.

* GameService: Funge da Service Layer (livello di servizio) per l'intera applicazione. Ha la responsabilità di astrarre l'accesso ai dati: recupera e salva le informazioni sul database tramite i Repository e le elabora per fornirle pronte all'uso ai Controller. Si occupa dell'avvio di una nuova battaglia o della ripresa di una vecchia, e ne gestisce la fine.

* BattleResult: DTO per incapsulare in modo pulito l'esito di un turno di battaglia, per poi comunicarlo all'EndController senza esporre logiche interne.

* AttackResult: DTO per incapsulare il risultato finale di uno scontro, usato per ottenere gli esiti di ogni attacco da mostrare durante un turno di battaglia.

### View: 

La gestione dell'interfaccia utente avviene attraverso:

* File FXML: Combattimento.fxml, Risultato.fxml, SchermataFinale.fxml, SchermataIniziale.fxml

* style.css: foglio di stile per garantire un aspetto grafico omogeneo alle varie schermate.

* File immagini

* SceneManager: Classe che collega la UI ai controller, consentendo il passaggio a altre schermate.

* Sprites: Classe che carica gli sprite dei personaggi, sfruttando il nome dei nemici o il tipo del personaggio per recuperare la corretta immagine.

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

* DataInitializer: Classe che si occupa di popolare il db al primo avvio dell'app con i dati del file json.

* EnemyData, GameData, MoveData, PlayerData: DTO usati per trasferire i dati del json a entità del db.

* data.json: File json che contiene le informazioni iniziali per avviare il gioco (nemici, mosse e tipologie di personaggi).

* persistence.xml: File di configurazione della persistenza

