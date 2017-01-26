Il diagramma delle classi mostra le classi di cui si compone il progetto.

![Class diagram]( https://raw.githubusercontent.com/IngSW-unipv/GoldRush/master/doc/goldrush.png )

- La classe `Town` gestisce il gioco, creando i partecipanti, richiedendo loro in quale sito intendono lavorare e infine informandoli dell'esito della giornata;
- la classe `Bank` registra la quantità complessiva di oro ottenuto da ciascun partecipante;
- la classe astratta `GoldDigger` rappresenta i partecipanti;
- `RandomDigger` e `RotatingDigger` sono esempi di partecipanti concreti;
- la classe `GoldRush` crea le classi iniziali, avvia il gioco e comunica il risultato finale.

Per ciascuna classe derivata da `GoldDigger` l'oggetto di classe `Town` crea un'istanza e la inserisce nell'elenco dei partecipanti.  Questa fase di registrazione avviene in automatico e non richiede nessun tipo di registrazione esplicita.