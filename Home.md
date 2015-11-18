LISTA COMANDI LINUX

mkdir    :    crea una directory     

ls    :    mostra il contenuto di una directory 

cp    :    copia file e directory 

mv    :    muove o rinomina un file o una directory 

rm    :    cancella file e directory 

pwd    :    mostra la directory corrente 

find    :    cerca un file tra le directory 

cat    :    mostra il contenuto di un file 

cd      :       permette di muoversi nel filesystem 

gedit	: permette di creare un file attraverso il terminale 




Visualizzare le directory: ls 

 Il comando ls (LiSt) elenca i file in differenti colori a seconda del formato di questi. 
Creare una directory: mkdir (nome directory) 

   Il comando mkdir (MaKeDIRectory) crea una directory. 
Cambiare directory: cd (directory/posizione) 

Il comando locate cerca all'interno del computer qualsiasi nome di file specificato. Utilizza una indicizzazione dei file all'interno del sistema per funzionare più velocemente: per aggiornare questa indicizzazione utilizzare il comando updatedb. Questo programma viene eseguito automaticamente giornalmente, se il computer viene lasciato acceso. Necessita dei privilegi di amministratore per essere eseguito (consultare la sezione chiamata “Root e sudo”). 

Modifica del testo 

Tutte le configurazioni e impostazioni sotto Linux sono salvate in file di testo. Benché sia possibile modificare le configurazioni con uno strumento grafico, qualche volta può essere necessario modificare un file "a mano". Gedit è l'editor di testo predefinito per Ubuntu. È possibile avviare Gedit selezionando Applicazioni->Accessori->Editor di testo. 

All'interno di questa guida Gedit è eseguito dalla riga di comando utilizzando gksudo, che avvia Gedit con privilegi di amministratore per poter modificare i file di configurazione. 


Se è necessario utilizzare un editor di testo dalla riga di comando, è possibile usare nano, un semplice e funzionale editor di testo. Ogni volta che lo si avvia dalla riga di comando, utilizzare questo comando, che assicura il non inserimento di interruzioni di riga: 

nano -w 

Copiare file 

Come per molte funzioni di Linux, avete una gamma di opzioni fra le quali scegliere quando maneggiate file e directory. Potete usare anche le wildcard. 

Per copiare un file, digitate il comando seguente: 

cp <filesorgente> <destinazione> 


Spostare un file 

Per spostare un file, usate il comando mv. Questo comando è simile a cp, ma sposta fisicamente il file da un punto a un altro, anzichè limitarsi a copiarlo. Per maggiori informazioni su mv, consultate la relativa pagina man digitando man mv. 

mv <filesorgente> <nomeCartella> 

Rinominare un file 

A dire il vero abbiamo già trattato in parte la funzione poichè quando copiate o spostate un file, potete anche rinominarlo. 

Per copiare il file della vostra directory di login nella sottodirectory, digitate: 

 Per copiare e rinominare il file sorgente con il nuovo file  digitate: 

cp <fileSorgente> <nomeCartella>/<nuovoNomeFile> 

 Se volete semplicemente rinominare il file e mantenere la sua posizione, digitate mv per spostarvi nella directory corrente: 

mv <fileSorgente> <nuovoNomeFile> 

Cancellare file e directory 

Per cancellare il file piglet.txt dalla directory tigger digitando il comando rm: 

rm <nomeFile> 

 Con un unico comando potete cancellare più file: 

rm fileSorgente> fileSorgente>
