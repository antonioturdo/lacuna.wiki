

Un “modulo digitale” è costituito dall’insieme di schermate necessarie alla compilazione di dati ed informazioni da parte di un utente al fine di completare una istanza da presentare tramite uno strumento digitale (sito web, app, etc…).

Il modulo digitale è rappresentato da un oggetto json, che ne descrive:

* la struttura (grafica e dati)
* i dati esterni accessibili al modulo
* le estrazioni di dati ammesse

I dati inseriti da un utente in un’istanza di un modulo digitale sono memorizzati in un oggetto json. Elementi fondamentali del modulo digitale sono i componenti, che possono essere generici o sviluppati ad-hoc per una particolare applicazione.

La definizione dei moduli e dei componenti è indipendente dal “motore” di gestione del modulo digitale, che effettua il rendering delle schermate, il salvataggio dei dati e l’estrazione degli stessi.

Nonostante ciò sembrano particolarmente adatti allo scopo tecnologie quali:

* Framework javascript basati su componenti (React/React Native) per il rendering
* DBMS basati su documenti (CouchDB) per il salvataggio e l’estrazione di dati

Anche l’implementazione dell’interfaccia grafica per la definizione e la gestione dei moduli, il cui utilizzo determina un significativo vantaggio rispetto a metodologie di sviluppo più tradizionale, è indipendente dalla definizione dei moduli e dei componenti, ma valgono le stesse considerazioni precedenti riguardo le tecnologie.

Alcuni componenti, detti “schermate”, utilizzano tutto lo spazio messo a disposizione del modulo. Il passaggio da una schermata ad un’altra avviene tramite un meccanismo di routing, richiamabile da altri componenti appositamente sviluppati. Ogni modulo ha una schermata iniziale.