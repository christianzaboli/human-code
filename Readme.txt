Scansionare un documento su piú fogli fronte-retro a mano

- Prendo il documento

- Leggo il documento e individuo il verso di della rilegatura
  - SE (il verso é giusto)
    ->  continuo
  - ALTRIMENTI
    ->  giro il documento affinché il verso sia giusto

- Controllo lo scanner
  - SE (lo scanner é acceso)
    ->  continuo
  - ALTRIMENTI
    ->  lo accendo e continuo

- Collego lo scanner ad un computer

- Creo una cartella e assegno il percorso di salvataggio dello scanner

- Posiziono il primo lato del documento sullo scanner e lo scansiono
  - SE  (il lato é stato scansionato)
    ->  continuo e giro il foglio
  - ALTRIMENTI
    ->  lo scansiono e continuo 

- Controllo lo stato degli scan
  - SE (entrambi i lati sono scannerizzati) 
    ->  passo al foglio successivo
  - ALTRIMENTI
    ->  Ripeti riga 21 e continuo


- Finché non ci sono due scan per singolo foglio
  - Se (non ci sono piu fogli da scansionare)
    -> Unifico il documento in un unico PDF
  - ALTRIMENTI 
    -> Ripeti riga 29
