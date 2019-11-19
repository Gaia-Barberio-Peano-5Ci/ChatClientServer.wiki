# _**SOCKET**_

Un socket è un **_oggetto software_** che **_permette l'invio e la ricezione di dati, tra host remoti_** (tramite una rete) o tra processi locali (Inter-Process Communication).
Più precisamente, il concetto di socket si basa sul modello Input/Output su file di Unix, quindi sulle operazioni di **_open, read, write e close_**; l'utilizzo, infatti, avviene secondo le stesse modalità, aggiungendo i parametri utili alla comunicazione, quali **_indirizzi, numeri di porta e protocolli._**

Socket locali e remoti in comunicazione formano una **_coppia_** (pair), composta da **_indirizzo e porta_** di client e server; tra di loro c'è una connessione logica.
Solitamente i sistemi operativi forniscono delle API per permettere alle applicazioni di controllare e utilizzare i socket di rete. Inoltre,la funzione dei socket è quella di **_indirizzamento dei processi._**


# _**FORMATO DI UN SOCKET ADDRESS**_

Dato che sui sistemi interlocutori possono esserci molti processi, bisogna avere un modo per **_indirizzare_** precisamente il processo con cui si sta dialogando.
Per questo si usano le **_porte:_** dei numeri che identificano i processi in esecuzione.

Gli interlocutori, quindi, memorizzano **_indirizzo e porta_** della controparte, in un **_indirizzo socket_**, formato così:

- _Indirizzo IP:_ 32 bit;
- _Numero di porta:_ 16 bit.

I numeri di porta sono stati definiti dalla IANA (Internet Assigned Numbers Authority), e si dividono in:

- Well-known (riservate a protocolli specifici): 20, 23, 25, 80, 110,…
- Non usate: 0
- Riservate per processi well-known: 1-255
- Riservate per altri processi: 256-1023
- Altre applicazioni: 1024-65535

Normalmente i numeri di porta assegnati ai processi (non well-known) sono a discrezione del sistema operativo. Si dice che il sistema operativo assegna delle porte _effimere_.

# _**DATAGRAMSOCKET**_

Sono basati su _**UDP**_, un protocollo a livello di trasporto che garantisce comunicazioni a bassa latenza (ideali per videochat, ad esempio), a discapito dell'affidabilità dei dati. Non esiste, infatti, controllo di flusso (ordinamento dei datagrammi e controllo degli errori).


![Inkedciiiaaao_LI](https://user-images.githubusercontent.com/56298575/69164270-f9a4a580-0aef-11ea-9fa0-5028ed84981b.jpg)


Dato che l'UDP non è un protocollo orientato alla connessione, non esiste la fase di connessione, ma il client comunica direttamente con il server, quando vuole.

_**1 – Creazione dei socket**_

Client e server creano i loro rispettivi _**socket**_, e il _**server**_ lo pone in _**ascolto**_ su una _**porta**_. Il socket del server non ha bisogno di una coda, in quanto i dati in entrata e in uscita non devono essere circoscritti all'interno di una connessione, quindi _**la comunicazione con diversi client si svolte sulla stessa interfaccia.**_

_**2 – Invio dei dati**_

Il _**client**_ invia direttamente i datagrammi al server. 

_**3 – Risposta del server**_

Il _**server**_ manda al client un eventuale _**risposta.**_ La comunicazione è quindi, costituita da un _**loop che dura finchè ci sono dati da inviare**_ e, ovviamente, finchè gli host sono raggiungibili.


# _**DATAGRAMPACKET**_

Un DatagramPacket è un _**messaggio**_ che può essere inviato o ricevuto. Se invii più pacchetti, potrebbe arrivare in qualsiasi ordine. Inoltre, la consegna dei pacchetti non è garantita.


***

_**Costruttori comunemente usati della classe DatagramPacket:**_

- _**DatagramPacket (byte [] barr, int length):**_ crea un pacchetto di datagrammi. Questo costruttore viene utilizzato per ricevere i pacchetti.
- _**DatagramPacket (byte [] barr, int length, InetAddress address, int port):**_ crea un pacchetto di datagrammi. Questo costruttore viene utilizzato per inviare i pacchetti.