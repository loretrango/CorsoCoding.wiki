\\\print("ciao")`
`print("fine")\\\

# 1. Programmare

Definizione: La programmazione è l'arte di far eseguire al computer una sequenza di istruzioni per risolvere un problema o svolgere una funzione.
Algoritmo:

È una “ricetta” o una sequenza di istruzioni ordinate e finite.

Ogni passaggio deve essere preciso, poiché il computer seguirà esattamente le istruzioni fornite, senza interpretazione o adattamenti.

Linguaggi di Programmazione:

Un modo per comunicare con il computer e dargli istruzioni.

Simili a linguaggi umani ma con strutture e regole più rigide.

Varietà di linguaggi: Python, Java, C++, ognuno con vantaggi specifici, ma con basi comuni come variabili, funzioni, cicli, e condizioni.

# 2. Python
Perché Python?:

Gratuito: software libero, senza costi di licenza.

Intuitivo e semplice: ideale per principianti; sintassi chiara che facilita l’apprendimento.

Versatile: ampiamente usato in intelligenza artificiale, sviluppo web, automazione, ecc.

Possibilità di Approfondimento: supporta progetti semplici e avanzati grazie alla sua comunità e documentazione.

Installazione:

Sul PC: scaricabile dal sito ufficiale Python.

Dispositivi mobili: App per Android e iOS (es. Pydroid3, Python IDE).

Online: IDE online come Online Python IDE per provare codice senza installazione.

# 3. Interfacce in Python
Interprete (Shell):

Ideale per testare rapidamente singole istruzioni.

Risponde immediatamente ai comandi, utile per test e debugging.
File di Testo:

Usato per scrivere e salvare programmi più complessi.

Esecuzione tramite l’interprete (comando "Run" o F5) per eseguire tutte le istruzioni insieme.

# 4. Concetti di Base
Operatori Aritmetici:

+ (somma), - (sottrazione), * (moltiplicazione), / (divisione).

// (divisione intera), % (modulo/remainder), ** (potenza).

Variabili:

Contenitori di dati a cui si assegna un nome.

I nomi dovrebbero essere descrittivi per rendere il codice leggibile (es. area, altezza, voto).

Esempio: area = base * altezza / 2.

Condizioni (if):

Controlla se una condizione è vera o falsa, permettendo al programma di prendere decisioni.

Struttura di base:
`if condizione:

    # codice da eseguire se vero

elif altra_condizione:

    # codice da eseguire se vera

else:

    # codice da eseguire in ogni altro caso`


Cicli:

For: ripete un’istruzione per un numero definito di volte. Es.:

for i in range(5):

    print(i)

While: ripete le istruzioni finché una condizione è vera. Es.:

a = 0

while a < 5:

    print(a)

    a += 1

# 5. Input e Output
Output con print():

Funzione per visualizzare risultati e messaggi sullo schermo.

Permette di concatenare stringhe, stampare risultati di calcoli, e formattare output.

Input con input():

Raccoglie dati dall’utente e li salva come stringa.

Necessario convertire l'input per eseguire calcoli numerici (es. int(input("Inserisci un numero: "))).

# 6. Tipi di Dato (Data Types)

Stringa (str): testo (es. "ciao").

Intero (int): numeri senza virgola (es. 5).

Float: numeri decimali (es. 3.14).

Booleano (bool): valore vero/falso (True o False).

Verifica Tipo: con type(), utile per confermare il tipo di una variabile (es. type(3.5) restituisce <class 'float'>).

# 7. Logica Booleana
Operatori Logici:

and: entrambe le condizioni devono essere vere.

or: almeno una delle condizioni deve essere vera.

Python è case-sensitive: distingue tra maiuscole e minuscole (es. print è corretto, Print genera errore).

# 8. Concetti Avanzati

Algoritmo di Euclide:

Metodo per trovare il massimo comune divisore (MCD) tra due numeri.

Procedura: sottrarre il numero minore dal maggiore ripetutamente finché i numeri non sono uguali (quello sarà l’MCD).

Applicazione in Python:

a = 72

b = 40

while a != b:

    if a > b:

        a -= b

    else:

        b -= a

print("MCD =", a)

