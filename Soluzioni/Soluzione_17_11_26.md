**Soluzione A1**  
**(a)** Insieme raggiungibile: **{(1,1), (42,1), (1,42)}**.  
- `(1, 1)`: `T1: x=1` → `T2: y=1` → `T1: if(y==0)` falso → `T2: if(x==0)` falso. Entrambi gli `if` vedono l'aggiornamento dell'altro: nessuno 42.  
- `(42, 1)`: `T1: x=1` → `T1: if(y==0)` vero → `T1: x=42` → `T2: y=1` → `T2: if(x==0)` falso (x vale 42).  
- `(1, 42)`: simmetrica: `T2: y=1` → `T2: if(x==0)` vero → `T2: y=42` → `T1: x=1` → `T1: if(y==0)` falso.  
**(b)** No, `(42, 42)` è **irraggiungibile**. Per assurdo: perché T1 esegua `x=42`, il suo test `y==0` deve avvenire **prima** che T2 esegua `y=1` (è l'unico modo in cui `y` vale 0). Perché T2 esegua `y=42`, il suo test `x==0` deve avvenire **prima** che T1 esegua `x=1`. Ma per ordine di programma in T2 l'istruzione `y=1` precede il test di `x`, e in T1 l'istruzione `x=1` precede il test di `y`. Si ottiene la catena ciclica:  
```  
T2: y=1  <  T2: if(x==0)  <  T1: x=1  <  T1: if(y==0)  <  T2: y=1  
   
```  
contraddizione: nessuna istruzione può precedersi. (Punto didattico: "entrambi vedono 0" richiede che entrambi i test precedano l'unico aggiornamento che toglie lo zero, ma l'ordine di programma chiude il cerchio.)  
**(c)** Con l'intero corpo in critical section i due corpi si serializzano. Chi entra per primo vede l'altra variabile ancora 0 e imposta 42: se va T1, esito `(42, 1)`; se va T2, esito `(1, 42)`. Insieme raggiungibile: **{(42,1), (1,42)}**. Scompare `(1,1)` — il "caso fortunato" in cui entrambi gli aggiornamenti precedono entrambi i test — perché la serializzazione impedisce che `x=1` e `y=1` completino prima dei due test. **Morale controintuitivo da far sottolineare:** la mutual exclusion non si limita a "evitare il disastro": cambia l'insieme degli esiti possibili, eliminando anche quelli benigni.  
**Soluzione A2**  
**(a)**  
- **Anomalia 1 (dati):** T1 esegue `count = 1` e avvia `produce()` (lo slot non è ancora pronto); T2 si interpone e completa la sua sezione: `consume()` legge un item **non ancora prodotto** (o, se lo slot conteneva il residuo della produzione precedente, consuma due volte lo stesso item). Interleaving: `T1: if(count==0) V` → `T1: count=1` → `T1: produce() [in corso]` → `T2: if(count>0) V` → `T2: count=0` → `T2: consume() [legge item incompleto]`.  
- **Anomalia 2 (invariante):** dopo `T2: count=0` e prima/durante `consume()`, l'invariante "count==1 ⇔ item presente" è rotta: `count=0` dichiara lo slot vuoto mentre l'item c'è ancora. Al giro successivo T1 vede `count==0` e lancia una nuova `produce()` **sovrascrivendo lo slot che T2 sta ancora leggendo**. Interleaving: `T1: count=1` → `T1: produce() [in corso]` → `T2: count=0` → `T2: consume() [in corso]` → `T1: if(count==0) V` → `T1: count=1` → `T1: produce() [sovrascrive lo slot in lettura]`.  
In entrambi i casi la causa è lo stesso pattern della lezione: *check* e *use* separati da un punto di preemption, senza atomicità della sequenza "test + modifica + operazione".  
**(b)** Con la mutex attorno a tutto il corpo di ogni `if`, il blocco "test + modifica di count + operazione" è atomico: T2 non può entrare nella sua sezione finché T1 non ha **completato** `produce()`, e T1 non può rilanciare una produzione finché T2 non ha **completato** `consume()`. Le interleaving di (a) richiedono che i due corpi si sovrappongano: impossibile.  
**Soluzione B1**  
**(a)**  
```  
void inc() { pthread_mutex_lock(&mutex_count); count++; pthread_mutex_unlock(&mutex_count); }  
 void dec() { pthread_mutex_lock(&mutex_count); count--; pthread_mutex_unlock(&mutex_count); }  
 int  get() { int r; pthread_mutex_lock(&mutex_count); r = count; pthread_mutex_unlock(&mutex_count); return r; }  
   
```  
Nota: in `get()` si copia in una locale e si ritorna dopo l'`unlock`: il valore non viene "esposto" durante il blocco.  
**(b)** Ogni lettore si mette in coda dietro lo scrittore (e dietro altri lettori): in un carico read-heavy il parallelismo crolla anche quando non c'è conflitto. È il compromesso della lezione: la mutex è la soluzione più semplice e sempre corretta, ma la meno parallela; il protocollo reader–writer (una sola scrittura alla volta, letture concorrenti) è il miglioramento standard quando le letture dominano (accennato come approfondimento).  
**(c)** `count++` e `count--` sono operazioni composte (letta, modificata, scritta). Sotto la mutex, nessun altro thread può accedere a `count` tra la lettura e la scrittura: chiunque legga (anche `get()`) deve prima acquisire la stessa mutex, quindi osserva solo il valore lasciato **completo** dal thread precedente. Nessun valore intermedio è mai esposto: la critical section rende la sequenza di istruzioni composte *atomica rispetto agli altri thread*.  
**Soluzione B2**  
**(a)** Arco thread→risorsa = richiesta, risorsa→thread = detenzione: `R → B` (R chiede B), `B → Bu` (Bu detiene B), `Bu → A` (Bu chiede A), `A → R` (R detiene A). Ciclo: **R → B → Bu → A → R** (lunghezza 4).  
**(b)** (1) *Mutual exclusion*: A e B sono mutex, un solo detentore alla volta. (2) *Hold and wait*: R detiene A aspettando B; Bu detiene B aspettando A. (3) *No preemption*: una mutex non può essere strappata al detentore. (4) *Circular wait*: il ciclo di (a). Tutte e quattro valgono ⇒ deadlock.  
**(c)** (i) *Riordino globale*: convenzione "si acquisisce sempre A prima di B" in **entrambi** i moduli. Elimina la *circular wait*: con un ordinamento totale delle risorse il grafo di attesa è strutturalmente aciclico. (ii) `trylock`: `lock(A); if (trylock(B) != 0) { unlock(A); nanosleep(casuale); riprova; }`. Elimina la *hold and wait*: nessun thread **aspetta** tenendo risorse (chi non ottiene B rilascia subito A). Il backoff deve essere **casuale**: con ritentativi deterministici e simultanei, i due thread entrano in lockstep (rilasciano e ritentano all'istante) e si instaura il *livelock* — progresso zero senza blocchi, il "deadlock vivo" della lezione.  
   
   
**Soluzione C1**  
**(a)** Con `full ∈ {0,1}`:  
*Producer:*  
```  
lock(mutex)  
 while (full)                 // in ciclo, mai if  
     wait(not_full)  
 deposita l'item nello slot  
 full = 1  
 signal(not_empty)            // dentro la CS, prima dell'unlock  
 unlock(mutex)  
   
```  
*Consumer:* simmetrico: `lock; while (!full) wait(not_empty); preleva; full = 0; signal(not_full); unlock`.  
**(b)** Con `if` il thread svegliato **non ricontrolla** la condizione. Interleaving con due consumer C1, C2, slot vuoto: C1 e C2 trovano `!full`, entrambi fanno `wait(not_empty)`. P deposita e fa **un solo** `signal`: risveglia C1. Nel buffer a uno slot il segnale "va bene" solo per C1: se invece il risveglio è **spurio** (o C1 viene svegliato per un segnale già "consumato" da un altro evento), con l'`if` C1 procede lo stesso e "preleva" uno slot vuoto. Con il `while`, C1 al risveglio — sotto la mutex, dopo che P ha già completato — rivede `full`: se è 0, torna a dormire. Il `while` rende il risveglio **idempotente**: i risvegli in eccesso o spurii sono innocui.  
**(c)** Non si perde. Se al momento del `signal` nessuno è in coda su `not_empty`, il segnale non fa nulla — ma non deve fare nulla: quando il consumer arriverà al suo `while`, **rilegge lo stato condiviso** (che il producer ha aggiornato *sotto la stessa mutex*, prima del `signal`) e trova `full = 1`, procedendo senza attendere. Il `signal` non è un messaggio persistente né la fonte di verità: è un'ottimizzazione per risvegliare chi è già in coda; la fonte di verità è la variabile `full`, protetta dalla mutex.  
**Soluzione C2**  
**(a)** `N=2`, buffer pieno (`full=2`), P1 e P2 in coda su `not_full`, C libero: `C: lock` → `C: preleva, full=1` → `C: signal(not_full)` → `C: unlock` → `P1: lock` → `P1: while(full=1): deposita, full=2, signal(not_empty)` → `P1: unlock` → `P2: lock` → `P2: while(full=2): wait(not_full)`. Il `signal(not_full)` di C ha risvegliato **un solo** producer (P1); P2 non era in coda e non ha ricevuto alcun segnale. E allora? Quando P2 arriva al `while`, **rilegge `full`** (aggiornato da C e da P1 sotto la mutex): se lo stato gli è sfavorevole torna a dormire, se è favorevole procede. **Nessun segnale è perduto perché il segnale non è la fonte di verità**: lo è lo stato condiviso, protetto dalla mutex; il `signal` vale solo come "risveglio anticipato" per chi è già in coda.  
**(b)** Con due mutex separate (una per la zona di scrittura, una per quella di lettura) e contatori `full`/`empty` condivisi: P può leggere `full < N` sotto la write-mutex, mentre C — sotto la read-mutex — modifica `full` **nel frattempo**. La decisione "posso depositare?" è basata su un valore stantio: "controlla + modifica" non è più atomico, e si reintroduce esattamente la race di A2. Con una sola mutex l'intera sequenza test→modifica→deposito è indivisibile: è il motivo per cui il protocollo della lezione usa una mutex sola per tutti gli accessi allo stato del buffer.  
   
**Soluzione D1**  
**(a)** RAG (arco thread→risorsa = richiesta, risorsa→thread = detenzione): `P_i → F_{(i+1) mod 5}` (P_i chiede la destra), `F_{(i+1) mod 5} → P_{i+1}` (P\_{i+1} la detiene come sinistra). Ciclo: **P0 → F1 → P1 → F2 → P2 → F3 → P3 → F4 → P4 → F0 → P0** (lunghezza 10). Il ciclo è condizione **necessaria** del deadlock in generale (con risorse multi-istanza un ciclo non basta: potrebbe restare un'istanza libera), ma qui ogni forchetta ha **una sola istanza**, quindi per ogni arco di richiesta la risorsa è già detenuta da un thread del ciclo: il ciclo diventa condizione **sufficiente** — deadlock.  
**(b)** Ordine di acquisizione: P0: F0→F1; P1: F1→F2; P2: F2→F3; P3: F3→F4; P4: **F0→F4**. In ogni caso crescente ⇒ esiste un ordinamento totale delle risorse ⇒ il grafo di attesa è aciclico ⇒ no *circular wait* ⇒ no deadlock.  
**(c)** Entrambe eliminano la *circular wait*, per meccanismi diversi: (i) P4 inverso — eliminazione **strutturale**: l'ordinamento crescente impedisce il ciclo anche con 5 filosofi al tavolo; (ii) 4 al tavolo — eliminazione **dinamica**: con 4 filosofi al tavolo e 5 forchette, se tutti detengono la sinistra, almeno una forchetta è libera e il "cerchio" non si chiude (manca il quinto nodo): il filosofo la cui destra è la forchetta libera procede e sblocca gli altri. Nessuna delle due elimina la *hold and wait*: i filosofi continuano a detenere una forchetta aspettando l'altra. (Domanda-trappola tipica: chi risponde "hold and wait" per la soluzione a 4 filosofi deve verificare con le definizioni di Coffman.)  
**Soluzione D2**  
**(a)** La mutex garantisce solo che `init` e `worker` non usino `data` **contemporaneamente**, non **chi va per primo**. Se `worker` acquisisce la mutex prima di `init`, legge `data` ancora non inizializzato (puntatore nullo → crash) e rilascia; `init` può poi partire: il danno è già fatto. La mutua esclusione è una proprietà di *contemporaneità*, non di *ordine*.  
**(b)** `sem_init(&ready, 0, 0)` in `main` prima di creare i thread. `init`: alloca, inizializza `data`, poi `sem_post(&ready)` — il post è l'evento "inizializzazione completa". `worker`: `sem_wait(&ready)` **prima** di toccare `data`, poi la usa. Il `wait` blocca `worker` finché l'evento non è avvenuto: col semaforo inizializzato a 0, `worker` non può andare per primo.  
**(c)** Il valore del semaforo passa da 0 a **1** e vi resta: i semafori non sono interruttori a pulsante ma **contatori** — il post non consumato persiste. Quando `worker` arriverà al `sem_wait`, il semaforo scende a 0 e `worker` prosegue immediatamente, senza aver mai atteso. Conseguenza didattica: un `post` fatto "troppo presto" non è un errore, mentre per un flag booleano lo sarebbe.  
**Soluzione D3**  
**(a)** `s=2`, esecuzione senza blocchi (i tre thread si alternano a ciclo completo):  
  
|  |  |  |  
| - | - | - |  
| **#** |  **Operazione** |  **s dopo** |  
| 1 |  T1: P(s) |  1 |  
| 2 |  T1: V(s) |  2 |  
| 3 |  T2: P(s) |  1 |  
| 4 |  T2: V(s) |  2 |  
| 5 |  T3: P(s) |  1 |  
| 6 |  T3: V(s) |  2 |  
  
   
Sequenza: 2→1→2→1→2→1→2. Nessun `P` blocca: `s` non scende mai a 0.  
**(b)** `s=1`: `T1: P(s)` → s=0 → `T2: P(s)` → **BLOCCO** (s=0). T2 riprende solo dopo `T1: V(s)`.  
**(c)** Il `P` di un thread si blocca **se e solo se** al momento del `P` ci sono già `m` thread dentro la sezione critica (s = 0): il numero di thread simultaneamente dentro la CS ha raggiunto il limite. Se `m ≥ n`, il limite non viene mai raggiunto e **nessun** thread blocca mai. (Il semaforo a `m` è il modello esatto di "al massimo m thread in CS": con m=1 è la mutex, con m = N>0 è la limitazione di risorse.)  
**Soluzione E1**  
**(a)** `Need = Max − Allocation`:  
  
|  |  |  |  |  
| - | - | - | - |  
| **Thread** |  **Allocation** |  **Max** |  **Need** |  
| T0 |  0,1,0 |  7,5,3 |  **7,4,3** |  
| T1 |  2,0,0 |  4,2,5 |  **2,2,5** |  
| T2 |  3,0,2 |  9,0,2 |  **6,0,0** |  
| T3 |  2,1,1 |  2,2,2 |  **0,1,1** |  
| T4 |  0,0,2 |  4,3,3 |  **4,3,1** |  
  
   
Somma Allocation = (7,2,7); totali = (10,5,10) ⇒ **Available = (3,3,3)**.  
**(b)** `Work = (3,3,3)`, `Finish = [F,F,F,F,F]`:  
- Giro 1: T0: A 7>3, no. T1: C 5>3, no. T2: A 6>3, no. **T3: (0,1,1) ≤ (3,3,3) ✓** → Work = (3,3,3)+(2,1,1) = **(5,4,4)**. seq=\[T3\].  
- Giro 2: T0: A 7>5, no. T1: C 5>4, no. T2: A 6>5, no. **T4: (4,3,1) ≤ (5,4,4) ✓** → Work = (5,4,4)+(0,0,2) = **(5,4,6)**. seq=\[T3,T4\].  
- Giro 3: **T1: (2,2,5) ≤ (5,4,6) ✓** → Work = (5,4,6)+(2,0,0) = **(7,4,6)**. seq=\[T3,T4,T1\].  
- Giro 4: **T2: (6,0,0) ≤ (7,4,6) ✓** → Work = (7,4,6)+(3,0,2) = **(10,4,8)**. seq=\[T3,T4,T1,T2\].  
- Giro 5: **T0: (7,4,3) ≤ (10,4,8) ✓** → Work = (10,4,8)+(0,1,0) = (10,5,8). seq=\[T3,T4,T1,T2,T0\].  
- Tutti Finish → **SAFE**. Sequenza: ⟨T3, T4, T1, T2, T0⟩. (Nota: la scansione "primo eleggibile trovato, poi riavvio" è quella della lezione; altre scelte di eleggibili danno sequenze diverse, stesso verdetto — la sicurezza è proprietà dello stato, non della sequenza.)  
**(c)** T1 richiede (1,0,2): `Request ≤ Need(T1)=(2,2,5)` ✓; `Request ≤ Available=(3,3,3)` ✓. Concessione simulata: Available = (2,3,1), Alloc(T1) = (3,0,0), Need(T1) = (1,2,3). Safety: Work=(2,3,1): T3 ✓ → (4,4,2); T4: (4,3,1) ≤ (4,4,2) ✓ → (4,4,4); T1: (1,2,3) ✓ → (7,4,4); T2: (6,0,0) ≤ (7,4,4) ✓ → (10,4,6); T0: (7,4,3) ≤ (10,4,6) ✓ → safe. **GRANT.**  
**(d)** T4 richiede (3,3,0): `Request ≤ Need(T4)=(4,3,1)` ✓; `Request ≤ Available=(3,3,3)` ✓. Simulazione: Available = (0,0,3), Alloc(T4) = (3,3,2), Need(T4) = (1,0,1). Safety: Work=(0,0,3): T0 no; T1: A 2>0 no; T2: A 6>0 no; T3: B 1>0 no; T4: A 1>0 no. **Nessun thread eleggibile → UNSAFE → WAIT.** T4 deve attendere e riprovare più tardi (nessuno stato è stato modificato: la concessione simulata si annulla).  
**(e)** Il Banker's concede una richiesta **solo** se lo stato risultante è safe: per costruzione il sistema resta dentro la regione safe, dove esiste almeno una sequenza in cui tutti i thread completano. Uno stato *unsafe* significa che *esiste* un'interleaving che porta a deadlock, **non** che il deadlock è certo: i thread potrebbero comunque completarsi in un ordine favorevole. Deadlock = tutti bloccati per sempre; unsafe = rischio, non certezza (errore concettuale tipico: si tratta di due regioni distinte del diagramma della lezione).  
**Soluzione E2**  
`Available = (0,0,0)`. Nessun thread ha Allocation nullo ⇒ `Finish = [F,F,F,F,F]`. `Work = (0,0,0)`.  
- Giro 1: **T0: Request (0,0,0) ≤ Work ✓** → Finish(T0), Work = (0,0,0)+(0,1,0) = **(0,1,0)**.  
- Giro 2: T1: A 2>0 no. T2: C 1>0 no. T3: A 1>0 no. T4: C 2>0 no. → più nessuno è eleggibile.  
- **Fine.**  
**(b)** In deadlock: **T1, T2, T3, T4**. T0 no (completato).  
**(c)** Con `Request(T2) = (0,0,0)`: il primo giro è identico (T0 finisce, Work=(0,1,0)); al secondo giro **T2 è ora eleggibile** (0,0,0) ≤ (0,1,0) ✓ → Work = (0,1,0)+(3,0,3) = **(3,1,3)**; poi T1: (2,0,2) ≤ (3,1,3) ✓ → (5,1,3); T3: (1,0,0) ✓ → (7,2,4); T4: (0,0,2) ✓ → tutti completano, **nessun deadlock**. La sola componente `1` su C nella richiesta originale di T2 chiude la cascata (C è detenuta per intero da T2 e T4, mai libera): piccola variazione, esito opposto. Messaggio didattico: la detection ragiona sulle richieste *correnti*, non sui desideri futuri.  
**(d)** La detection usa **Request** (richiesta corrente, nota a runtime) per stabilire chi è **già** intrappolato — intervento a posteriori, seguito da recovery (vittima, rollback). Il Banker's usa **Need** (massimo futuro dichiarato in anticipo) per concedere solo richieste che mantengano lo stato safe — intervento a priori, senza mai entrare nel deadlock.  
**Soluzione E3**  
**(a) Detection + recovery.** Le proprietà che decidono: (1) le righe su cui una transazione scriverà non sono note all'inizio (dipendono dai dati letti a runtime) → impossibile dichiarare i massimi futuri richiesti dal Banker's e impossibile fissare un ordinamento totale di lock a priori → avoidance e prevenzione escluse; (2) il rollback è economico (UNDO log) → la recovery è a buon mercato, condizione che rende praticabile la detection; (3) i deadlock sono rari ma possibili → non vale la pena pagare il costo continuo dell'avoidance (una SAFETY di O(m·n²) a *ogni* richiesta, con n e m enormi), né il rischio zero dell'ostrich in un sistema i cui clienti sono proprio le transazioni. (L'ostrich resta la scelta dei kernel general-purpose; in un DB i clienti pagherebbero l'hang.)  
**(b)** (1) Il detector (campionamento periodico del grafo di attesa thread→riga) individua il ciclo e sceglie la **vittima**: tipicamente la transazione col minor lavoro già compiuto (minimo costo di rollback). (2) La vittima viene **rollata indietro**: si legge l'UNDO log in reverse, si ripristinano i valori originali, si annullano le modifiche. (3) Si **rilasciano** tutti i row lock tenuti dalla vittima: il ciclo si spezza e le transazioni sopravvissute procedono. (4) L'**applicazione** riceve il codice errore "deadlock detected", deve catturare l'eccezione e **ritentare** la transazione (spesso con backoff): la recovery del motore non sostituisce il retry dell'applicazione.  
   
**(c)** L'ordinamento totale richiede di conoscere, *prima* di prendere il primo lock, **tutte** le righe che la transazione bloccherà. In SQL l'insieme delle righe dipende dai risultati delle query precedenti (indici, valori letti): non è definibile a priori ⇒ la prevenzione per ordinamento è inapplicabile; si è costretti su detection+recovery.  
