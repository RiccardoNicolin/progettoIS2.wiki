Progetto: Servizio Web per tracciare le serie tv viste e commentarle  
Id Gruppo: 17  
Membri team:  
> Carbone Ettore  
> Masera Leonardo  
> Nicolin Riccardo  

Sprint Backlog
>  https://docs.google.com/spreadsheets/d/1uiF9YwkwFRcNMnHyZtZD0MlIGNuvynC8UjDMl4SvZkA/edit?usp=sharing

Definition of Done:  
> Il codice è completo e funzionante rispetto alla richiesta
>  Il codice non presenta bug o casi di funzionalità fallace, o ne presenta in misura accettabile
>  Il codice è commentanto adeguatamente
>  Il codice è stato rivisto da almeno 2 membri del gruppo
>  Il codice è stato correttamente inserito nel programma principale e sono stati risolti eventuali problemi nati da tale operazione

Organizzazione Repository:
> Tutti i file necessari all'UI sono nella cartella "public"
> La cartella "VisualizeAPI" contiene i file per avviare il server ("server.js") e un middleware ("app.js").
> "VisualizeAPI" contiene 1 sottocartella ("api") la quale per ora è vuota tranne che per una sottocartella ("routes") che contiene i file che implementano i vari metodi REST della nostra applicazione.
> Tutti i file necessari al testing sono nella cartella "test"
> I file relativi al DB sono nella cartella principale, iniseme ai file di configurazione dei vari servizi esterni (Travis CI e Heroku), i file di package e il file con la definizione delle API.

Schema Architettura:
![](https://cdn.discordapp.com/attachments/765913748488847391/781098555259224094/Architecture_ver_alt21024_1.jpg)
Metodologia di workflow:
> Abbiamo deciso di il "git feature branch workflow", quindi un branch dedicato ad ogni feature e poi abiamo eseguito il merge con il main

Commenti sullo sprint:
> Dinamiche di gruppo:
> > Ci siamo organizzati per sentirci giornalmente per aggiornarci con i nostri progressi, ma alcune volte non abbiamo fatto un daily scrum ma delle
> > sessioni più lunghe per aiutarci a sistemare eventuali bug o errori di codice.
> > Durante i daily scrum sono emersi alcuni problemi relativi a dei bug e durante la gestione di alcune parti di codice abbiuamo avuto problemi relativi
> > all'uniformità del codice (es. nomi di variabili usate in più file o standard di nomenclatura) che abbiamo risolto facilmente parlando tra di noi.
> > Abbaimo usato principalmente telegram per organizzare i daily scrum e il ritmo di lavoro, mentre per parlarci abbiamo usato principalmente Discord.

> Altre problematiche emerse:
> > Abbiamo avuto alcuni problemi nell'imparare a usare strumenti che noi non abbiamo mai usato (principalmente nessuno di noi aveva un'esperienza
> > pregressa di git)
> > Abiiamo avuto difficoltà a stimare correttamente il tempio necessario per completare alcune parti dello sprint
> Principali prescrizioni SCRUM:
> > Divisione del lavoro in task abbastanza piccole
> > Divisione dei vari task tra i vari membri del gruppo

Testing:
> https://docs.google.com/spreadsheets/d/1gWc5eovC6JDR3mJ4es9P-Sx7xAfx2W7C4eSSOjnm27A/edit?usp=sharing

Heroku:
> https://secret-retreat-87773.herokuapp.com/

How To Demo:
> In Locale:
> > * Clonare la repository git in locale (git clone https://github.com/RiccardoNicolin/progettoIS2.git)
> > * Nella cartella "ProgettoIS2" eseguire il comando "npm install" per installare tutti i moduli necessari al funzionamento dell'applicazione (express, bcrypt, jest, superagent, supertest)
> > * Eseguire il comando "node ./VisualizaAPI/server.js" per avviare l'applicazione: nella console compare il link a "hhtp://localhost:3000/" dove si può vedere l'UI dell'applicazione.
> > * Per eseguire i test segnati nel documento linkato sotto Testing eseguire il comando "npm run test".

> In Heroku
> > Aprire l'applicazione in Heroku seguendi il link "https://secret-retreat-87773.herokuapp.com/"

> DEMO UI
> > Nella Home Page è presente un input testuale per cercare serie attraverso il nome completo (Per avvaire la ricerca bisogna premere il bottone "SEARCH", premere invio da tastiera non funziona). 
> >  Il risultato comparirà sotto la barra in forma di Link alla serie
> > Premendo il link "REGISTER" si verrà indirizzati a una pagina contenente un form per inserire i propri dati (ogni utente deve avere sia username che email unici).
> > Nella pagina Home sono presenti dei link alle 2 serie di default.
> > Aprendo un link a una serie si viene reindirizzati alla pagina con i dettagli della serie, dove è possibile aggiungere un voto premendo i bottoni con un numero.
> > Premendo "New Comment" comparirà un form per inserire un commento (bisogna compilare entrambi i campi)
> > Commenti, Voti e utenti creati scompaiono una volta chiuso il browser, visto che dobbiamo ancora implementare un DB tramite MongoDB.

Sprint 1 Review:
> Abbiamo finito 3 user story su 6, mentre una 4 è stata iniziata ma non finita, con un efficienza di circa 70% delle ore preventivate.
> Le user story mancanti e quella iniziata verranno implementate durante il secondo sprint, così come verrà reimplemetato il DB.
> Probabilmente parte del materiale previsto per il primo sprint e non completato è dovuto al fatto che abbiamo avuto delle difficoltà ad imparare ad usare le tecnologie necessarie.
> Utilizzermo l'efficenza effettiva di questo sprint per cercare di stimare meglio le ore di lavoro effetivamente disponibili per il secondo sprint in modo da decidere in maniera ottimale le user story da implementare.





