# Prompt per l'agente AI collegato a GitHub

Lavora sul repository Android Supernova (upstream: tanujnotes/Supernova), partendo dalla release v0.3.2 o dal branch più vicino disponibile. Prima controlla branch, versione e stato dei sorgenti; crea un branch dedicato e non sovrascrivere la release upstream.

## Obiettivo

Completa una build personalizzata, in italiano, verificabile e installabile di Supernova. L'app deve poter cambiare lingua dalle impostazioni appropriate per la versione Android. Aggiungi le personalizzazioni richieste qui sotto, ma prima controlla cosa è già implementato nella base: griglia Home/cassetto, dock, gesti, animazioni, icone/etichette, schede/widget, ordinamento e backup possono già essere disponibili. Non duplicare opzioni esistenti: migliora o documenta quelle già presenti e implementa soltanto le lacune reali.

## Vincoli di implementazione

- Il progetto upstream contiene già Kotlin. Per il nuovo codice preferisci Java; è ammesso Kotlin soltanto quando è davvero necessario per collegare componenti Java a schermate o architetture esistenti. Mantieni i tocchi Kotlin piccoli e spiegati nel riepilogo.
- Mantieni licenza, attribuzioni e requisiti del progetto upstream. Non rimuovere avvisi, controlli privacy, permessi o test.
- Non eseguire l'APK durante l'analisi e non introdurre accessi di rete o permessi non necessari.
- Non inserire, richiedere o committare chiavi di firma, keystore, password, token o credenziali.
- Non dichiarare compatibilità o completamento senza test che lo dimostrino.

## Audit e funzionalità

- Audit iniziale: crea una tabella con ogni idea e stato attuale (già presente, parziale, mancante), indicando file/classi coinvolti. Le idee da verificare sono:
  - profili/temi salvabili e applicabili rapidamente (per esempio Lavoro, Notte, Weekend);
  - palette e colori personalizzati;
  - icone, forma, dimensione ed etichette;
  - griglie indipendenti e controlli per orientamento;
  - cambio o programmazione dello sfondo per orario/giorno;
  - gesti e azioni configurabili;
  - animazioni regolabili e riduzione animazioni;
  - dock flessibile;
  - cartelle intelligenti/regole di raggruppamento;
  - schede/tab e ordinamento del cassetto;
  - schede e widget modulari;
  - esportazione/importazione di temi o profili;
  - accessibilità, contrasto, dimensione testo e feedback aptico.
- Implementa le lacune reali con UI italiana, stringhe in risorse Android traducibili, impostazioni persistenti, comportamento accessibile e test. Non trasformare modifiche di impostazioni in operazioni distruttive sui dati dell'utente.
- Colore personalizzato per singolo widget, stile Nova: menu contestuale del widget con preset, scelta colore esadecimale/ruota colore se esiste già un componente riutilizzabile, e ripristino dei colori di sistema. Salva la preferenza per ID dell'istanza del widget e cancellala quando l'istanza viene rimossa.
  - La tinta deve agire soltanto sui widget che leggono le risorse colore dinamiche del sistema; non applicare un overlay indiscriminato a contenuti arbitrari.
  - Verifica l'API AppWidgetHostView.setColorResources e i limiti della versione Android/SDK del progetto. Mostra un messaggio chiaro e disattiva l'opzione dove la piattaforma non supporta o limita l'override.
  - Conserva tema chiaro/scuro e contrasto leggibile; includi test per persistenza, ripristino e widget non compatibili.
- Lingue: completa la traduzione italiana delle stringhe dell'app e verifica il selettore lingua. Le stringhe nuove non devono essere hard-coded in Java/Kotlin; usare values/strings.xml e values-it/strings.xml (e risorse pluralizzate quando servono).

## Build, test e risultato

- Usa il Gradle Wrapper del repository, JDK 17, Android SDK/Build Tools corrispondenti al compileSdk del progetto. Su GitHub Actions usa un runner Linux con memoria sufficiente; non abbassare le impostazioni di memoria del progetto per mascherare errori.
- Esegui almeno: test unitari disponibili, lint, :app:assembleDebug; correggi gli errori introdotti dalla patch. Se i test richiedono device/emulatore non disponibile, indicarlo esplicitamente.
- Aggiungi/aggiorna un workflow GitHub Actions manuale (workflow_dispatch) che compili l'APK debug e carichi app/build/outputs/apk/debug/app-debug.apk come artifact. Il workflow non deve firmare una release con credenziali inventate.
- Lascia l'APK debug separato dall'app ufficiale se il progetto usa applicationIdSuffix. Spiega che una build con firma diversa non aggiorna l'installazione ufficiale e può richiedere disinstallazione.
- Apri una PR o lascia un branch con modifiche piccole e reviewabili. Nel riepilogo finale fornisci: feature effettivamente aggiunte, feature già presenti non duplicate, file cambiati, comandi/test con esito, link all'artifact APK e limitazioni note. Se la build fallisce, riporta il log reale e non presentare una build precedente/immutata come APK aggiornata.
