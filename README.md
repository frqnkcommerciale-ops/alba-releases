# Alba

Alba è un'assistente personale per Android che ti aiuta a organizzare la giornata: routine, sveglie, promemoria e due chiacchiere quando serve. Nasce da un'idea semplice: stare vicino a chi la usa senza chiedere un account, senza mandare i tuoi dati in giro e senza dipendere da un servizio esterno.

Si apre con il saluto, la data di oggi e un tema caldo che ricorda l'alba. Da lì puoi muoverti tra quattro sezioni:

- **Chat**: scrivi o detti con la voce. Alba capisce comandi come «Svegliami domani alle 7», «Aggiungi meditazione alle 8» o «Che sveglie ho?». La dettatura si ferma da sola dopo qualche secondo di silenzio e invia il messaggio.
- **Routine**: organizza la giornata con attività e orari, spunta quelle completate e filtra quelle che restano da fare.
- **Sveglie**: imposta sveglie ricorrenti o una tantum. Su Android quelle ricorrenti vengono passate all'app Orologio di sistema, così continui a usarle come sempre; le una tantum restano gestite da Alba.
- **Impostazioni**: tema chiaro, scuro o di sistema, nome, modello AI locale e aggiornamenti.

## Privacy e intelligenza locale

Alba tiene tutto sul telefono: routine, sveglie, messaggi e preferenze restano nel dispositivo. Anche l'AI lavora in locale quando il telefono supporta WebGPU; se non è disponibile, subito pronto un motore a regole che funziona comunque offline.

L'unica connessione a Internet che Alba si concede è il controllo degli aggiornamenti: legge l'ultima release pubblicata qui e, se c'è una versione nuova, ti propone di scaricarla. Nessun dato personale viene inviato.

## Come si aggiorna

Questo repository pubblico contiene solo gli asset di release: l'APK firmato (`alba.apk`), il manifest `aggiornamenti.json` con la versione e lo SHA-256, e le note della release.

Alba controlla gli aggiornamenti all'avvio, al massimo una volta ogni 24 ore, oppure quando premi «Controlla aggiornamenti» nelle Impostazioni. Se trova una versione nuova la scarica, verifica che il file sia integro e firmato da Alba e apre l'installer di Android. Il sistema chiede sempre conferma prima di installare: Android non permette installazioni silenziose fuori dal Play Store.

Se installi Alba per la prima volta, scarica l'APK più recente dalla sezione **Releases**. La prima versione con l'aggiornamento automatico è la 0.1.3: da lì in avanti gli aggiornamenti successivi arrivano direttamente dall'app.

## Com'è fatta

Alba è un'app web costruita con React, TypeScript, Vite e Tailwind CSS, impacchettata per Android con Capacitor. I plugin nativi sono scritti su misura per tre cose: sveglie nell'app Orologio di sistema, riconoscimento vocale e aggiornamento in-app. La grafica e i testi sono in italiano.

Il codice sorgente resta nel repository locale del progetto; qui vengono pubblicate solo le versioni pronte da installare.

## Stato

Alba è un progetto personale in continua evoluzione, pensato per essere semplice da usare ogni mattina. Le release pubblicate qui sono firmate e verificate; se qualcosa non funziona, apri pure una segnalazione nelle Issues.
