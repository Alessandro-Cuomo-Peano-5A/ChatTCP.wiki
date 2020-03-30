# ChatTCP

***


Il sistema creato in classe permette di far collegare più **client**, ovvero gli utenti, con un unico **server**, scambiandosi messaggi come in una chat.
Il codice è stato scritto in **JAVA** utilizzando **NetBeans**.

La connessione tra i vari client e il server avviene tramite la creazione di un Socket, che con l'inserimento di un indirizzo e una porta crea il collegamento.


# SERVER

***


Classi presenti: **ServerTCP**, **SocketWorker**, **GestioneMex**.

Il **Server** attende le richieste di collegamento dei client che vengono gestite con la creazione di un socket per ogni connessione.
I socket per la gestione dei collegamenti sono gestiti dalla classe **SocketWorker** che con le interfacce **MessaggeReceived** e **SendMessage** gestisce i collegamenti dei vari client.
Il Server richiede all'utente la porta sulla quale deve rimanere in ascolto dalle eventuali connessioni dei client. La comunicazione con i client viene gestita creando un socket attraverso la classe **ServerSocket**.

# CLIENT

***


Classi presenti: ClientTCP, Listener.

Il **Client** si occupa di chiedere all'utente l'indirizzo IP e la porta del server con cui collegarsi. All'interno di ClientTCP viene avviato un thread che rimane sempre in ascolto per i messaggi che provengono dal server.
La scrittura dei messaggi viene gestita grazie alle classi **PrintWriter** e **BufferedReader** che si occupano della gestione dei flussi di caratteri.
La classe **Listener**, utilizzando il metodo **Run()**, si occupa di gestire i flussi di caratteri provenienti dal server. Anche in questa classe è presente la classe **BufferedReader**.