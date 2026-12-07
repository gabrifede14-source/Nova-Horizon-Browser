# Compilare Supernova custom1 in locale

Questa cartella contiene il sorgente upstream v0.3.2 (tanujnotes/Supernova, pulito, senza modifiche).
Il prototipo del selettore colore per-widget e le altre personalizzazioni sono specificati in
`PROMPT_GITHUB_AGENT.md` alla radice del workspace: sono da implementare (in Java, con i piccoli
tocchi di collegamento in Kotlin) da un agente collegato a GitHub, che dovrà anche compilare e
testare la patch prima di considerarla pronta. La patch non è stata ancora compilata o verificata
su dispositivo; compilarla è il passo di verifica.

## Requisiti

- JDK 17
- Android SDK Platform 37.0 (il progetto usa compileSdk 37)
- Android SDK Build-Tools 36.0.0 o 36.1.0 (il progetto non fissa una versione esplicita)
- Almeno 8 GB di RAM consigliati per la compilazione completa Kotlin/Android
  (gradle.properties del progetto chiede -Xmx4g: non abbassarlo per mascherare errori di memoria)
- Connessione Internet al primo build per scaricare Gradle 9.7.1 (wrapper) e le dipendenze Maven

Accetta le licenze SDK tramite Android Studio o `sdkmanager --licenses`.

## Linux / macOS

Shell

    export JAVA_HOME="/percorso/al/jdk-17"
    export ANDROID_HOME="$HOME/Android/Sdk"
    export ANDROID_SDK_ROOT="$ANDROID_HOME"
    chmod +x gradlew
    ./gradlew :app:assembleDebug

## Windows PowerShell

PowerShell

    $env:JAVA_HOME = "C:\percorso\al\jdk-17"
    $env:ANDROID_HOME = "$env:LOCALAPPDATA\Android\Sdk"
    $env:ANDROID_SDK_ROOT = $env:ANDROID_HOME
    .\gradlew.bat :app:assembleDebug

L'APK debug firmato automaticamente si trova in:

    app/build/outputs/apk/debug/app-debug.apk

La variante debug usa il suffisso applicazione `.debug`: può essere installata accanto alla release
ufficiale per provarla, ma non la aggiorna e non migra i dati. Per una release installabile al posto
di quella ufficiale serve una firma privata propria; una firma diversa richiede la disinstallazione
della versione ufficiale e può cancellarne i dati locali. Non distribuire mai il keystore o le sue
password.

## Nota su questa copia

- Il sorgente è upstream v0.3.2 invariato; le personalizzazioni (selettore colore per-widget stile
  Nova, traduzione italiana completa, selettore lingua) sono descritte nel prompt per l'agente e
  vanno implementate come patch reviewabili, preferendo Java per il nuovo codice e lasciando i tocchi
  Kotlin piccoli e spiegati.
- Il colore dei widget è previsto per widget che leggono le risorse dinamiche Android e su
  Android 12–15; Android 16+ va lasciato disattivato in via prudenziale finché non verificato.
- La build si esegue su una macchina con JDK 17 e almeno 8 GB di RAM, oppure su GitHub Actions con il
  workflow `.github/workflows/build-debug-apk.yml` incluso qui (artifact: supernova-custom1-debug-apk).
  Il workflow non firma release e non usa credenziali inventate.
- In questo ambiente di lavoro la compilazione non è possibile: i repository Maven
  (maven.google.com, repo.maven.apache.org, plugins.gradle.org) e le distribuzioni di Gradle
  (services.gradle.org, release-assets.githubusercontent.com) non sono raggiungibili. JDK 17 e
  Android SDK sono comunque installati qui per analisi e preparazione.
