#Cliente
Siamo la classe 4^BI dell'istituto "J.C. Maxwell" di Nichelino.
Vorremo riuscire a digitalizzare il nostro registro cartaceo in modo da eliminare
completamente i registri cartacei che ogni tanto risultano del tutto inefficenti.
Vogliamo far si che esistano due versioni del programma che andrà a sostituire il nostro
registro carteceo: una versione per lo studente e uno per il professore.
Questo programma dovrà essere capace di memorizzare in maniera permanente i voti di ciascuna materia da parte dei professori e per ciascuno di noi visualizzari voti senza che si vadano a perdere tali informazioni.
Il registro dovrà visualizzare la media totale dei voti di ogni studente e in base a tale media, visualizzare se
è a rischio bocciatura (media minore di 6.00) o promosso (media maggiore o uguale a 6.00).
Per ogni studente si vuole anche visualizzare le sue generalità principali ( nome, cognome, anno di nascita e sesso).
Ogni utente per accedere dovrà essere in posesso di un username e una password  •iniziali• già preimpostate da Voi.

-La versione per i professori:
•Potrà visualizzare tutti i voti di tutti gli studenti
•Media totale voti
•Generalità personali di ogni studente
•La possibilità di aggiungere voti per singola materia
•Potrà avere la possibilità di modificare la password del proprio account

-La versione per lo studente:
•Potrà visualizzare i voti propri di ciascuna materia
•Potrà visualizzare la media totale propria
•Potrà visualizzare le proprie informazioni riservate ( nome, cognome, anno di nascita e sesso)
•Potrà avere la possibilità di cambiare la password del proprio account

Se i costi non sono elevati, vorremmo anche avere un interfaccia grafica per semplificare le cose a chi di computer non
se ne intende più di tanto.
Ma ovviamente se questo non fosse possibile la versione console va più che bene!


Versione 1:*   Utilizzerà un interfaccia console con tutte le relative funzioni citate sopra. Dedicata al professore che potrà accedervi con Username e Password
Versione 2:*   Utilizzerà un interfaccia console con tutte le relative funzioni citate sopra. Dedicata allo studente che potrà accedervi con Username e Password
Versione 3:    Utilizzerà un interfaccia grafica per semplificare la visualizzazione e l'uso di tale programma


Specifiche ESTERNE per Versione 1

E.1 Registro Elettronico deve memorizzare in maniera non volatile le votazioni di ogni studente per ogni materia
registro elettronico deve visualizzare la media per ogni materia e visualizzare lo stato (a rischio bocciatura/ promosso)

Specifiche INTERNE

I.1 il Registro Elettronico verra' realizzato usando JAVA come linguaggio di programmazione
Il registro dovrà contenere un database pe rquanto riguarda sia le credenziali del log-in sia per i voti
dovra eseguire una procedura che calcoli la media

Architettura

Macro Blocchi

interfaccia utente
struttura dati
scomposizione in componenti piu' semplici

Data la semplicita' del progetto i Macro Blocchi corrispondono ai componenti piu' semplici

P.s: Vogliamo far si che si possa connettere un utente alla volta al registro. In caso fosse connesso già qualcuno e un altra
persona cerchi di accedere, dovrà visualizzare un messaggio di errore.
E in caso una persona resti inattiva per più di 10 minuti venga fatto il log-out dal suo account.

