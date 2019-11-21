# _DESCRIZIONE CLIENT_

La composizione della cartella Client è la seguente:

- ClientChat: è la classe principale che esegue il progetto

- [GUI](https://github.com/Gaia-Barberio-Peano-5Ci/ChatClientServer/wiki/GUI)(Interfaccia utente grafica)

- Client: contiene UDPSocket e il suo metodo per inviare e ricevere



Un client utilizza un [DatagramSocket](https://github.com/Gaia-Barberio-Peano-5Ci/ChatClientServer/wiki/Socket,-DatagramSocket-&-DatagramPacket.) che è una tipologia di socket che utilizza una connessione basata sul protocollo UDP. Ciò significa che l’invio dei dati avviene mediante il trasferimento di piccoli datagrammi, senza garantire il corretto ordine d’arrivo e la correttezza dell’informazione. Il client e il server non instaurano una vera a propria connessione, ma il client comunica direttamente con il server, quando vuole. 

Il DatagramSocket viene utilizzato in due modi:

_**1. Per "parlare":**_ quando l'utente desidera inviare un messaggio utilizza il pulsante "Invia". Il pulsante Invia chiama il metodo di invio del client che consente a DatagramSocket di inviare un DatagramPacket al socket specificato (indirizzo IP e porta). In altre parole, questo pulsante chiama un metodo che recupera semplicemente il messaggio scritto dall'utente nel campo di input e lo invia al server. 
`udp_socket.send (user_input.getText ());`


Il messaggio inviato è suddiviso in 3 parti:

- NOME UTENTE CLIENT

- INVIO TEMPO

- MESSAGGIO DELL'UTENTE

Queste parti sono separate da una sequenza univoca di due caratteri ($ #) utilizzata da StringTokenizer per recuperare nome utente, ora e messaggio. Questo è utile per il Server per riconoscere i vari messaggi inviati da un client. 

_**2. Per "ascoltare":**_ non appena un client si connetterà ad un server, inizierà ad attendere di ricevere messaggi dal server. Una volta ricevuto uno, il messaggio verrà visualizzato nella sezione di output.

`udp_socket.recieve ();`