# Risposta al Cliente
Salve, 
da quanto letto abbiamo capito che la vostra richiesta consiste nella creazione di un progetto dati riferito alla sostituzione del vostro registro elettronico cartaceo. Ottima idea. Per fare un breve riassunto con le modifiche che noi pensiamo siano abbastanza importanti possiamo dire che: Il **SW*** ( Software = Programma) del registro dovrà avere un interfaccia unica ( Console o Grafica, ma noi pensiamo di optare per quella grafica) , ma con l'unica differenza che in base ai dati con cui si accede ( professore o studente) le informazioni visualizzate cambiano.

 Il professore infatti potrà visualizzare tutti i voti degli studenti della Vostra classe potrà visualizzare tramite apposita sezione tutte le informazioni private dello studente come: nome, cognome, data di nascita e sesso. E cosa più importante potrà aggiungere in ogni materia i voti ottenuti. E oltre a questo avrà anche la possibilità in caso di necessità di poter cambiare la password.

Lo studente invece a differenza del professore potrà visualizzare solamente i suoi voti e le sue generalità personali. E oltre a questo avrà anche la possibilità in caso di necessità di poter cambiare la password.
Possiamo aggiungere il fatto che da come detto, al registro potrà accedere una persona alla volta; a proposito di questo abbiamo pensato a una soluzione migliore: le carratteristiche non cambieranno, solamente che saranno distinti i professori dagli studenti, in modo da poter far accedere contemporaneamente uno studente e un professore. Secondo Noi è molto più utile così. In caso sia loggato già qualcuno in quella categoria ( professore o studente);

# Specifiche Esterne:

**Il registro di classe disporrà di 2 versioni in base all'utente che effettuerà l'accesso**

**Specifiche ESTERNE per Versione Studente.**

• E.S.1 Registro Elettronico deve visualizzare in maniera permanente le votazioni di ogni studente per ogni materia.

• E.S.2 Potranno essere visualizzate e modificate le generalità dello studente (nome, cognome, anno di nascita e sesso).

• E.S.3 L'utente potrà apportare la modifica della propria password per accedere al servizio.

**Specifiche ESTERNE per Versione Professore.**

• E.P.1 Registro Elettronico deve visualizzare e dare la possibilità di aggiungere e modificare in maniera permanente le votazioni di ogni studente per la propria materia.

• E.P.2 Potranno essere visualizzate le generalità dello studente (nome, cognome, anno di nascita e sesso).

• E.P.3 L'utente potrà apportare la modifica della propria password per accedere al servizio.


# Specifiche INTERNE

• S.I.1 Il Registro Elettronico verrà realizzato usando JAVA come linguaggio di programmazione.

• S.I.2 Il registro dovrà contenere semplici File di testo (.txt) usati come database per quanto riguarda sia le credenziali del log-in sia per i voti che per le generalità e le varie informazioni.

• S.I.3 Vogliamo far si che si possa connettere un utente alla volta al registro. In caso fosse connesso già qualcuno e un altra persona cerchi di accedere, dovrà visualizzare un messaggio di errore.

• S.I.4 In caso una persona resti inattiva per più di 10 minuti venga fatto il log-out dal suo account. 
# Macro Blocchi
• _**Interfaccia utente**_

• _**Struttura dati**_

• _**File usati come Database in Locale**_

• _**Gestione account**_

• _**Formule per la gestione dei voti**_

# Suddivisioni in Blocchi più semplici

• Questo primo progetto prevede Macro Blocchi già di per se semplici quindi lavoreremo direttamente sui macro blocchi.
