Installare Ruby on Rails su Ubuntu è molto semplice, basta usare apt, ma ... se si vogliono gestire più versioni di ruby o di rails sullo stesso sistema, o se si vuole essere certi, che quando si andrà ad installare Rails sul sistema di produzione, non ci siano sorprese con le versioni dei pacchetti, è meglio utilizzare rbenv ([https://github.com/rbenv/rbenv](https://github.com/rbenv/rbenv)). rbenv, è ben documentato, ma eseguire i vari passi può essere noioso. Questi script servono a velocizzare le varie operazioni. 

# Utilizzo

Aggiungere a ciascuno script i permessi di esecuzione. Eseguire tutti gli script in ordine numerico (01.., 02.., 03.., etc). Dopo il secondo script, eseguire il logout e subito dopo rieffettuare il login. Alcuni script non sono necessari, ma forniscono informazioni che potranno tornare utili in futuro.

# Cosa fa ciascuno script
+ **01-installazionePackages.exe**
Script di "preparazione" che installa dei pacchetti che serviranno nei passaggi successivi.
+ **02-installazione-rbenv.exe**
Esegue il pull dal repository git di rbenv. Compila rbenv. Modifica il file .bashrc. Chiede di effettuare il logout e subito dopo il login.
+ **03-checkrbenv.exe**
Permette di verificare se l'installazione di rbenv è andata a buon fine.
+ **04-upgraderbenv.exe**
Se si vuole aggiornare rbenv, questo script esegue nuovamente il pull dal repository.
+ **05-installazione-rbenv-plugin.exe**
Installa un plugin di rbenv necessario per i passaggi successivi (l'installazione consiste nel pull di un repository git).
+ **06-upgrade-rbenv-plugin.exe**
Riesegue il pull dal repository del plugin.
+ **07-show-ruby-versions.exe**
Mostra le versioni di ruby che possono essere installate.
+ **08-install-ruby-2.2.2.exe**
Installa la versione 2.2.2 di ruby. 
+ **09-install-rails-4.2.1.exe**
Installa la versione 4.2.1 di rails.