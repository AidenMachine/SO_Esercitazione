**Esercitazione di 2 ore — Gestione della concorrenza**  
**Corso:** Sistemi Operativi (Sapienza, a.a. 2026/27) **Durata:** 120 minuti · **Modalità:** individuale, carta e penna (niente computer) **Fondamento:** Lezioni 3.1–3.5 (threads e memoria condivisa; lock; variabili di condizione; semafori; deadlock). Ogni quesito cita la lezione da cui trae spunto.  
**Indicazioni per gli studenti**  
- Rispondete a **tutti** i quesiti: non è una prova a punti, ma un allenamento. La qualità conta più della fretta.  
- Dove si chiede un interleaving, scrivete le istruzioni eseguite in ordine cronologico indicando il thread che le esegue (es. `T1: x = y + 1`).  
- Dove si chiede un grafo di allocazione di risorse (RAG), usate la convenzione delle lezioni: arco **thread → risorsa** = "la risorsa è richiesta", arco **risorsa → thread** = "la risorsa è detenuta".  
- Un'affermazione "impossibile/irraggiungibile" va **dimostrata**: indicate la catena di eventi (o la condizione) che la rende impossibile.  
  
---  
**Parte A — Threads, memoria condivisa e race condition (Lez. 3.1) · \~20 min**  
**Quesito A1 — Valori finali possibili**  
Due thread condividono `int x = 0;` e `int y = 0;`:  
```  
// T1                      // T2  
 x = 1;                     y = 1;  
 if (y == 0)                if (x == 0)  
     x = 42;                   y = 42;  
   
```  
(a) Determinate **tutto** l'insieme delle coppie finali `(x, y)` possibili, e per ciascuna scrivetene un'interleaving che la produce. (b) La coppia `(42, 42)` è raggiungibile? Dimostrate la risposta con una catena di precedenza tra le istruzioni dei due thread. (c) Supponete ora che ciascun thread avvolga **l'intero corpo** (assegnazione, test e eventuale scrittura di 42) in una critical section sotto una mutex `m`. Quale insieme di coppie finali resta raggiungibile? Quale coppia "benigna" scompare, e perché?  
**Quesito A2 — Race condition su un buffer a uno slot**  
Il codice seguente gestisce un buffer a uno slot con un producer (T1) e un consumer (T2); `count` vale 1 quando lo slot è pronto, 0 quando è vuoto (invariante: `count == 1` ⇔ item presente):  
```  
// T1 (producer)                 // T2 (consumer)  
 while (1) {                      while (1) {  
     if (count == 0) {               if (count > 0) {  
         count = 1;                    count = 0;  
         produce();                    consume();  
     }  
 }  
 }  
   
```  
(a) Individuate due distinte situazioni anomale prodotte da interleaving: una che riguarda i **dati** (cosa legge il consumer), una che riguarda l'**invariante** `count`. Mostrate ciascuna con un'interleaving esplicita. (b) Spiegate perché nessuna delle due si verifica se il corpo di ogni `if` è protetto da una singola mutex condivisa.  
  
---  
**Parte B — Lock e mutui esclusivi (Lez. 3.2) · \~20 min**  
**Quesito B1 — Progettare le critical section**  
Un contatore condiviso `int count = 0` deve supportare, chiamate in parallelo da molti thread:  
```  
void inc()   { /* count++ */ }  
 void dec()   { /* count-- */ }  
 int  get()   { /* ritorna count */ }  
   
```  
(a) Scrivete le tre funzioni usando una singola mutex `mutex_count`, rispettando la regola *lock → uso → unlock* senza mai chiamare funzioni bloccanti dentro la critical section. (b) Qual è il costo, in termini di parallelismo, di proteggere **anche** `get()` con la stessa mutex in un carico dominato dalle letture? Collegatelo al compromesso correttezza/parallelismo della lezione. (c) Dimostrate in 3–4 righe che, con la soluzione di (a), nessun thread può mai osservare `count` in uno stato "mezzo aggiornato".  
**Quesito B2 — Deadlock per inversione di ordine**  
Due moduli indipendenti usano due mutex globali `A` e `B`:  
```  
// modulo Rete (thread R)              // modulo Buffer (thread Bu)  
 pthread_mutex_lock(&A);                 pthread_mutex_lock(&B);  
 pthread_mutex_lock(&B);                 pthread_mutex_lock(&A);  
 ... uso ...                             ... uso ...  
 pthread_mutex_unlock(&B);               pthread_mutex_unlock(&A);  
 pthread_mutex_unlock(&A);               pthread_mutex_unlock(&B);  
   
```  
(a) Nello stato in cui R detiene `A` e chiede `B`, e Bu detiene `B` e chiede `A`, disegnate il RAG (con la convenzione thread→risorsa = richiesta, risorsa→thread = detenzione) e indicate il ciclo. (b) Verificate che le quattro condizioni di Coffman siano tutte soddisfatte in questo stato. (c) Proponete due correzioni diverse: (i) riordino globale delle acquisizioni; (ii) `trylock` della seconda mutex con rilascio della prima e backoff casuale. Per ciascuna, indicate quale condizione di Coffman viene eliminata e, per la (ii), perché il backoff deve essere casuale.  
  
---  
**Parte C — Variabili di condizione (Lez. 3.3) · \~25 min**  
**Quesito C1 — Buffer a un solo slot**  
Progettate un buffer a **un solo slot** con un producer e un consumer, usando una mutex `mutex` e due cv `not_full` e `not_empty`, con lo stato `full ∈ {0,1}` (slot occupato/vuoto).  
(a) Scrivete le due sequenze esatte di chiamate (`lock`, `wait`, `signal`, `unlock`), nella giusta posizione. (b) Perché il test della condizione deve stare in un **ciclo** (`while (full) wait(...)`) e non in un `if`? Costruite un'interleaving (usate due consumer) in cui la versione con `if` sbaglia. (c) Nel protocollo della lezione il `signal` avviene **dentro** la critical section, prima dell'`unlock`. Che cosa succede se, al momento del `signal`, il thread da svegliare non è ancora arrivato al suo `wait`? Il segnale si "perde"?  
**Quesito C2 — Producer–consumer multi-slot: nessun segnale perso**  
Si usi il protocollo standard della lezione per un buffer a `N` slot: una sola mutex `mutex` per tutti gli accessi, contatore `full`, cv `not_full` e `not_empty`; il producer deposita e poi `signal(not_empty)`, il consumer preleva e poi `signal(not_full)`.  
(a) Con `N = 2` e buffer pieno, P1 e P2 bloccati su `not_full`, e C libero: mostrate un'interleaving in cui il `signal(not_full)` di C sveglia **un solo** producer (P1), mentre P2 non è in coda e non riceve alcun segnale; spiegate perché P2 non resta comunque bloccato indefinidamente, e qual è la **fonte di verità** del protocollo. (b) Qual è il difetto, per i contatori condivisi, di usare due mutex separate (una per la zona di scrittura, una per quella di lettura) al posto di una sola? Argomentatelo in termini di atomicità dell'operazione "controlla + modifica".  
  
---  
**Parte D — Semafori (Lez. 3.4) · \~25 min**  
**Quesito D1 — Dining philosophers (5 filosofi)**  
(a) Con la strategia ingenua (ogni filosofo prende prima la forchetta **sinistra** `F_id`, poi la **destra** `F_{(id+1) mod 5}`), considerate lo stato in cui tutti e cinque detengono la sinistra e chiedono la destra. Disegnate il RAG: contiene un ciclo? È deadlock? Distinguite con una frase il ruolo di *necessario* e *sufficiente* alla luce del fatto che ogni forchetta ha **una sola istanza**. (b) Applicata la soluzione asimmetrica della lezione (P4 prende prima la **destra**, cioè F0, poi la sinistra F4), verificate che tutti i filosofi acquisiscano in ordine **crescente** di numero di forchetta, e spiegate in una riga perché il grafo di attesa diventa aciclico. (c) Confrontate le due soluzioni di prevenzione: (i) P4 inverso, (ii) massimo 4 filosofi al tavolo (semaforo `room` inizializzato a 4, preso prima di mangiare). Quale condizione di Coffman elimina ciascuna? Indicate anche la condizione che **nessuna** delle due elimina (e perché).  
**Quesito D2 — Sincronizzazione, non mutua esclusione**  
Un thread `init` alloca e inizializza un puntatore globale `data`; un thread `worker` deve usare `*data` **solo dopo** che `init` ha completato l'inizializzazione.  
(a) Spiegate perché una mutex **non** garantisce quest'ordine temporale: cosa succede se `worker` acquisisce la mutex per primo? (b) Definite il protocollo con un semaforo `ready` inizializzato a **0**: chi esegue `wait`, chi esegue `post`, e in quale istante. (c) Se `init` posta `ready` **prima** che `worker` arrivi al `wait`, qual è il valore del semaforo in quel momento e come si comporta `worker` quando arriva?  
**Quesito D3 — Tracciare i valori**  
Tre thread operano su un semaforo `s` e su un contatore `k = 0` (aggiornato atomicamente, solo a scopo di tracciamento):  
```  
T1: P(s); k++; V(s);  
 T2: P(s); k++; V(s);  
 T3: P(s); k++; V(s);  
   
```  
(a) Con `s` inizializzato a **2**, tracciate un'esecuzione in cui nessun thread blocca: indicate il valore di `s` dopo ogni `P` e `V`. (b) Con `s` inizializzato a **1**, trovate un'interleaving in cui almeno un `P` blocca e indicatelo. (c) Generalizzate: con `s = m` e `n` thread identici, in che condizione esatta si blocca il `P` di un thread? In che relazione tra `m` e `n` nessuno blocca mai?  
  
---  
**Parte E — Deadlock: avoidance, detection, scelta di progetto (Lez. 3.5) · \~30 min**  
**Quesito E1 — Banker's Algorithm a mano**  
Sistema con 5 thread (T0–T4) e 3 tipi di risorsa (A, B, C); istanze totali: **A = 10, B = 5, C = 10**.  
  
|  |  |  |  
| - | - | - |  
| **Thread** |  **Allocation (A,B,C)** |  **Max (A,B,C)** |  
| T0 |  0, 1, 0 |  7, 5, 3 |  
| T1 |  2, 0, 0 |  4, 2, 5 |  
| T2 |  3, 0, 2 |  9, 0, 2 |  
| T3 |  2, 1, 1 |  2, 2, 2 |  
| T4 |  0, 0, 2 |  4, 3, 3 |  
  
   
(a) Calcolate la matrice `Need = Max − Allocation` (riga per riga) e il vettore `Available` (totali − somma delle allocation). (b) Eseguite passo passo l'algoritmo di sicurezza: ad ogni giro indicate il thread eleggibile (ricordando che `Need ≤ Work` va verificata **componente per componente**), il nuovo `Work` e la sequenza di completamento. Lo stato è **safe**? (c) T1 richiede `(1, 0, 2)`: applicate l'algoritmo di richiesta nei suoi passaggi (`Request ≤ Need`, `Request ≤ Available`, concessione simulata, riesame della sicurezza). Esito: GRANT o WAIT? (d) Al posto di T1, T4 richiede `(3, 3, 0)`: stesso procedimento. Esito? (e) In due frasi: perché il Banker's non lascia mai la regione safe, e in che senso preciso uno stato *unsafe* non coincide col deadlock?  
**Quesito E2 — Detection con risorse multi-istanza**  
Stessi thread di E1, ma con istanze totali **A = 7, B = 2, C = 7** (quindi `Available = (0,0,0)`) e **richieste correnti** invece di massimi futuri:  
  
|  |  |  |  
| - | - | - |  
| **Thread** |  **Allocation (A,B,C)** |  **Request (A,B,C)** |  
| T0 |  0, 1, 0 |  0, 0, 0 |  
| T1 |  2, 0, 0 |  2, 0, 2 |  
| T2 |  3, 0, 3 |  0, 0, 1 |  
| T3 |  2, 1, 1 |  1, 0, 0 |  
| T4 |  0, 0, 2 |  0, 0, 2 |  
  
   
(a) Eseguite l'algoritmo di detection: `Work = Available`, `Finish[i] = true` solo per i thread che non detengono risorse; giro per giro, chi è eleggibile (`Request ≤ Work`) e come cresce `Work`. (b) Quali thread risultano in deadlock? (c) Variazione: se la richiesta di T2 fosse `(0, 0, 0)` invece di `(0, 0, 1)`, com'è l'esito? Riportate solo la parte di traccia che cambia. (d) Due frasi: quale matrice usa la detection e quale il Banker's, e perché l'una serve a *trovare* e l'altro a *non entrare* nel deadlock.  
**Quesito E3 — Scelta di progetto**  
Un database relazionale: lock a livello di riga, transazioni dalla durata variabile, UNDO log con rollback economico, deadlock rari ma possibili.  
(a) Tra prevenzione (ordinamento dei lock), avoidance (Banker's), detection+recovery e ostrich, quale strategia adottereste? Giustificate citando almeno tre proprietà del sistema che decidono la scelta. (b) Descrivete in quattro passi cosa fa il motore al rilevamento del deadlock (vittima, UNDO log, rilascio lock, responsabilità dell'applicazione). (c) In due righe, perché l'ordinamento totale dei lock è impraticabile in questo contesto?  
  
---  
