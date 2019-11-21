# _DESCRIZIONE SERVER_

La composizione della cartella Server è la seguente:

- ServerChat: contiene il metodo principale
- [GUI](https://github.com/Gaia-Barberio-Peano-5Ci/ChatClientServer/wiki/GUI) (GraphicalUser Interface)
- ServerSocket: contiene tutti i metodi e la gestione delle eccezioni


Il server è in grado di ascoltare nella porta UDP-Echo specifica, assegnata a 7 (porta modificabile dal campo di input iniziale), grazie a [DatagramSocket](https://github.com/Gaia-Barberio-Peano-5Ci/ChatClientServer/wiki/Socket,-DatagramSocket-&-DatagramPacket.) che è una tipologia di socket che utilizza una connessione basata sul protocollo UDP. Ciò significa che l’invio dei dati avviene mediante il trasferimento di piccoli datagrammi, senza garantire il corretto ordine d’arrivo e la correttezza dell’informazione. Il client e il server non instaurano una vera a propria connessione, ma il client comunica direttamente con il server, quando vuole.


Quando il server riceve un messaggio il socket (classe _**ServerSocket**_) classifica il tipo di messaggio,grazie a StringTokenizer:

- _Connetti (200connect $ # username):_ cerca il nome utente indicato. Se viene trovato restituirà un invalid_user poichè ogni utente deve essere univoco; in caso contrario, nome utente, IP e porta vengono salvati e invierà un elenco di utenti connessi (elenco all_user $ #) e gli ultimi 10 messaggi inviati, con lo stesso formato di un messaggio normale

- _Disconnect (200disconnect $ # username)_: elimina tutte le informazioni relative a quel nome utente (IP e porta)

- _Messaggio (nome utente $ # time $ # message):_ trasmesso ad ogni altro client connesso

- _Cambia nome utente (change_user $ # nuovo nome utente):_ cambia il nome utente, cercando l'IP e la porta di quel client


***


Il server è in grado di inviare messaggi, grazie a [DatagramPacket](https://github.com/Gaia-Barberio-Peano-5Ci/ChatClientServer/wiki/Socket,-DatagramSocket-&-DatagramPacket.). In effetti, tali pacchetti possono memorizzare il socket di ricezione (IP e porta). Pertanto, DatagramSocket sa dove inoltrare quel pacchetto. Gli unici server di messaggi che possono inviare sono:

- Messaggi Eco: uguale al messaggio originale (nome utente $ # time $ # message)
- Messaggi di errore: invalid_user $ #
- Elenco di tutti gli utenti: all_user $ # list
