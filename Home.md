# Gold Rush

Si tratta di un semplice gioco che viene utilizzato come base per un'esercitazione sull'utilizzo di git e github.

**I vincitori del gioco avranno diritto di prelazione sulla scelta dei progetti d'esame.**

I partecipanti al gioco interpretano un gruppo di cercatori d'oro che cercano di arricchirsi durante la corsa all'oro del diciannovesimo secolo.
I cercatori vivono in un villaggio e, ogni giorno, si recano in uno dei siti minerari circostanti per estrarre la maggior quantità d'oro possibile.
I siti sono tutti ugualmente produttivi e differiscono soltanto per la loro distanza dal villaggio.
Nel scegliere il sito, oltre alla sua distanza, i cercatori dovranno inoltre tenere in considerazione il fatto che un sito affollato è meno remunerativo di uno poco sfruttato.

## Regole del gioco
Il gioco consiste in una simulazione di *M* giornate di lavoro.
Per ciascuna giornata ai cacciatori viene richiesto di scegliere in quale dei sei siti minerari disponibili intende lavorare.
Alla fine della giornata si calcola la quantità di oro ricavata tenendo conto che:
- una giornata di lavoro dura 12 ore, compreso il tempo per recarsi al sito e per rientrare al villaggio;
- un'ora di lavoro effettivo consente di ricavare un massimo di 5 grammi di oro;
- il ricavato per ciascun cercatore è inversamente proporzionale al numero di cercatori che in quel giorno hanno lavorato nello stesso sito.

In pratica, il ricavato *Gi* di ciascuno degli *Ni* cercatori che in quel giorno hanno scelto di lavorare nell'*i*-esimo sito è dato dalla formula: 

![formula](https://latex.codecogs.com/png.latex?G_i&space;=&space;5&space;\\times&space;\\frac{12&space;-&space;2&space;T_i&space;/&space;60}{N_i}),

dove *Ti* indica la distanza, espressa in minuti di viaggio, tra il sito e il villaggio.  Le distanze dei sei siti minerari sono pari a 30, 140, 200, 240, 280 e 310 minuti di viaggio. 

Il punteggio finale di ciascun cacciatore d'oro è rappresentato dalla somma delle quantità d'oro ricavate nelle singole giornate.

I dettagli di carattere tecnico sono presentati nel testo degli [[Esercizi]].