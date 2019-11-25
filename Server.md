# _DESCRIZIONE SERVER_

La composizione della cartella ChatServer è la seguente:

- ChatServer: contiene il metodo principale
- [GUI](https://github.com/Gaia-Barberio-Peano-5Ci/ChatClientServer/wiki/GUI) (GraphicalUser Interface)
- ClientServer: serve per la connessione tra client e server


Il server è in grado di ascoltare nella porta UDP-Echo specifica, assegnata a 7777, grazie a [DatagramSocket](https://github.com/Gaia-Barberio-Peano-5Ci/ChatClientServer/wiki/Socket,-DatagramSocket-&-DatagramPacket.) che è una tipologia di socket che utilizza una connessione basata sul protocollo UDP. Ciò significa che l’invio dei dati avviene mediante il trasferimento di piccoli datagrammi, senza garantire il corretto ordine d’arrivo e la correttezza dell’informazione. Il client e il server non instaurano una vera a propria connessione, ma il client comunica direttamente con il server, quando vuole.


***


Il server è in grado di inviare messaggi, grazie a [DatagramPacket](https://github.com/Gaia-Barberio-Peano-5Ci/ChatClientServer/wiki/Socket,-DatagramSocket-&-DatagramPacket.). In effetti, tali pacchetti possono memorizzare il socket di ricezione (IP e porta). Pertanto, DatagramSocket sa dove inoltrare quel pacchetto. 