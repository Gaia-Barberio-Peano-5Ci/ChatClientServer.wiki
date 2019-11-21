# _GUI (Graphical User Interface)_

Quando si dota un programma di una GUI cambia completamente il ciclo di vita del programma, infatti  una volta che viene visualizzata una GUI, la JVM fa partire un nuovo thread che si chiama _**“AWT thread”**_, mantiene sullo schermo la GUI stessa, cattura eventuali eventi su di essa.
Quindi un’applicazione che fa uso di GUI, una volta lanciata, rimane in attesa dell’input dell’utente e termina solo in base a un determinato input.

# _Abstract Window Toolkit (AWT)_
AWT è una libreria per creare interfacce grafiche utente che sfruttano componenti dipendenti dal sistema operativo, e ciò
significa che eseguendo la stessa applicazione grafica su sistemi operativi differenti, lo stile dei componenti grafici (“Look & Feel”) sarà imposto dal sistema operativo.

![Immagine](https://user-images.githubusercontent.com/56298575/69331515-32aa5a80-0c55-11ea-8cd5-f0451b63ced5.png)
