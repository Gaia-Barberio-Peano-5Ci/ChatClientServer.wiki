# _**SOCKET**_

Un socket è un oggetto software che permette l'invio e la ricezione di dati, tra host remoti (tramite una rete) o tra processi locali (Inter-Process Communication).
Più precisamente, il concetto di socket si basa sul modello Input/Output su file di Unix, quindi sulle operazioni di open, read, write e close; l'utilizzo, infatti, avviene secondo le stesse modalità, aggiungendo i parametri utili alla comunicazione, quali indirizzi, numeri di porta e protocolli.

Socket locali e remoti in comunicazione formano una coppia (pair), composta da indirizzo e porta di client e server; tra di loro c'è una connessione logica.
Solitamente i sistemi operativi forniscono delle API per permettere alle applicazioni di controllare e utilizzare i socket di rete. Inoltre,la funzione dei socket è quella di indirizzamento dei processi.

# _**DATAGRAMSOCKET**_

Sono basati su UDP, un protocollo a livello di trasporto che garantisce comunicazioni a bassa latenza (ideali per videochat, ad esempio), a discapito dell'affidabilità dei dati. Non esiste, infatti, controllo di flusso (ordinamento dei datagrammi e controllo degli errori).


![Inkedciiiaaao_LI](https://user-images.githubusercontent.com/56298575/69164270-f9a4a580-0aef-11ea-9fa0-5028ed84981b.jpg)


Dato che l'UDP non è un protocollo orientato alla connessione, non esiste la fase di connessione, ma il client comunica direttamente con il server, quando vuole.

_**1 – Creazione dei socket**_

Client e server creano i loro rispettivi socket, e il server lo pone in ascolto su una porta. Il socket del server non ha bisogno di una coda, in quanto i dati in entrata e in uscita non devono essere circoscritti all'interno di una connessione, quindi la comunicazione con diversi client si svolte sulla stessa interfaccia.

_**2 – Invio dei dati**_

Il client invia direttamente i datagrammi al server. Da notare che possiamo avere due numeri di porta diversi, perchè una potrebbe essere dedicata solo al traffico in uscita, l'altra solo in entrata; questo dipende dalla configurazione dell'host. In sostanza, non è detto che la porta locale del client coincida con quella remota del server.

_**3 – Risposta del server**_

Il server manda al client un eventuale risposta. La comunicazione è quindi, costituita da un loop che dura finchè ci sono dati da inviare e, ovviamente, finchè gli host sono raggiungibili.

