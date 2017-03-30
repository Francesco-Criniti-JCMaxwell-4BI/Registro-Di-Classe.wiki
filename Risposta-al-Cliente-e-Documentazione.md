# Risposta al Cliente
Salve, 
da quanto letto abbiamo capito che la vostra richiesta consiste nella creazione di un progetto dati riferito alla sostituzione del vostro registro elettronico cartaceo. Ottima idea. Per fare un breve riassunto con le modifiche che noi pensiamo siano abbastanza importanti possiamo dire che: Il **SW*** ( Software = Programma) del registro dovrà avere un interfaccia unica ( Console o Grafica, ma noi pensiamo di optare per quella grafica) , ma con l'unica differenza che in base ai dati con cui si accede ( professore o studente) le informazioni visualizzate cambiano.

 Il professore infatti potrà visualizzare tutti i voti degli studenti della Vostra classe con relativa media totale ( A proposito di questo pensiamo che visualizzare anche la media unica della materia si un dato importante), visualizzare in base a tale media se è a rischio bocciatura o no tenendo conto di una soglia di 6.00; potrà visualizzare tramite apposita sezione tutte le informazioni private dello studente come: nome, cognome, data di nascita e sesso. E cosa più importante potrà aggiungere in ogni materia i voti ottenuti. E oltre a questo avrà anche la possibilità in caso di necessità di poter cambiare la password.

Lo studente invece a differenza del professore potrà visualizzare solamente i suoi voti e le sue generalità personali, insieme alle medie totali delle singole materie per poi visualizzare anche quella totale. E oltre a questo avrà anche la possibilità in caso di necessità di poter cambiare la password.
Possiamo aggiungere il fatto che da come detto, al registro potrà accedere una persona alla volta; a proposito di questo abbiamo pensato a una soluzione migliore: le carratteristiche non cambieranno, solamente che saranno distinti i professori dagli studenti, in modo da poter far accedere contemporaneamente uno studente e un professore. Secondo Noi è molto più utile così. In caso sia loggato già qualcuno in quella categoria ( professore o studente), e qualcuno cercasse di effettura il log-in, gli verrà visualizzato un messaggio di errore ("Qualcuno è già loggato nel SW"); e come richiesto ogni 10 minuti di inattività colui che ha effettuato il log-in verrà disconesso dal SW.

# Specifiche Esterne:

**Il registro di classe disporrà di 2 versioni in base all'utente che effettuerà l'accesso**

**Specifiche ESTERNE per Versione Studente.**

• E.S.1 Registro Elettronico deve visualizzare in maniera permanente le votazioni di ogni studente per ogni materia.

• E.S.2 Registro elettronico deve visualizzare la media per ogni materia e visualizzare se la materia è sufficiente                     oppure insufficiente.

• E.S.3 Lo studente potrà visualizzare la media complessiva delle materie.

• E.S.4 In base al numero di materie insufficienti l'utente potrà visualizzare se il giudizio è a rischio di rinvio al giudizio oppure se a rischio bocciatura.

• E.S.5 Potranno essere visualizzate e modificate le generalità dello studente (nome, cognome, anno di nascita e sesso).

• E.S.6 L'utente potrà apportare la modifica della propria password per accedere al servizio.

**Specifiche ESTERNE per Versione Professore.**

• E.P.1 Registro Elettronico deve visualizzare e dare la possibilità di aggiungere e modificare in maniera permanente le votazioni di ogni studente per la propria materia.

• E.P.2 Registro elettronico deve visualizzare la media per la propria materia e visualizzare se la materia è sufficiente oppure insufficiente.

• E.P.3 Potranno essere visualizzate le generalità dello studente (nome, cognome, anno di nascita e sesso).

• E.P.4 L'utente potrà apportare la modifica della propria password per accedere al servizio.


# Specifiche INTERNE

• S.I.1 Il Registro Elettronico verrà realizzato usando JAVA come linguaggio di programmazione.

• S.I.2 Il registro dovrà contenere semplici File di testo (.txt) usati come database per quanto riguarda sia le credenziali del log-in sia per i voti che per le generalità.

• S.I.3 Il Registro Elettronico dovrà eseguire una procedura che calcoli la media e per i Professori dovrà visualizzare quella della propria materia per lo Studente visualizzare quella di ogni singola materia.

• S.I.4 Il Registro Elettronico per quanto riguarda lo stato dello studente (Rischio Sospensione Giudizio, Rischio Bocciatura) dovrà fare questo ragionamento:

-Materie insufficienti >=1 & <4 ------> Rischio Sospensione Giudizio

-Materie insufficienti >3 ------> Rischio Bocciatura

• S.I.5 Vogliamo far si che si possa connettere un utente alla volta al registro. In caso fosse connesso già qualcuno e un altra persona cerchi di accedere, dovrà visualizzare un messaggio di errore.

• S.I.6 In caso una persona resti inattiva per più di 10 minuti venga fatto il log-out dal suo account.

# Macro Blocchi
• _**Interfaccia utente**_

• _**Struttura dati**_

• _**File usati come Database in Locale**_

• _**Gestione account**_

• _**Formule per la gestione dei voti**_

# Suddivisioni in Blocchi più semplici

• Questo primo progetto prevede Macro Blocchi già di per se semplici quindi lavoreremo direttamente sui macro blocchi.
