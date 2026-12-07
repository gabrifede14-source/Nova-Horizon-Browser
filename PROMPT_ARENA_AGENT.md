# Prompt per Arena Agent (arena.ai/agent) con connettore GitHub — compilazione Supernova

Lavora come agente Arena con il **connettore GitHub attivo**. Il file `supernova_source.zip`
(o la cartella `supernova_source/`) allegato a questa conversazione contiene il progetto Android
Supernova (upstream: tanujnotes/Supernova, release v0.3.2) con le personalizzazioni richieste.
Il tuo compito è **solo compilare e consegnare l'APK debug**: non aggiungere funzioni nuove.

## Risultato atteso

Un file `app-debug.apk` funzionante, scaricabile dall'utente, con relativo report onesto di come
è stato prodotto (link alla run, log reali in caso di errori, limitazioni note).

## Vincoli

- Usa il **connettore GitHub** (o `gh`/`git` equivalente) per creare il repository, caricare i
  sorgenti e avviare la build. Non chiedere credenziali all'utente.
- **Non inserire, richiedere o committare** chiavi di firma, keystore, password, token o
  credenziali. La build deve usare solo il keystore debug generato automaticamente da Gradle.
- Non firmare release, non inventare certificati, non modificare `applicationIdSuffix`: la variante
  debug usa il suffisso `.debug` e deve restare installabile accanto all'app ufficiale.
- Non eseguire l'APK emulando l'app: la verifica si limita a build, test e lint.
- Non dichiarare "fatto" senza l'artifact scaricato. Se la build fallisce, riporta il log reale
  e non presentare una build precedente come risultato aggiornato.

## Passi

1. **Verifica il sorgente.** Deve contenere `gradlew`, `settings.gradle.kts`, `app/` e
   `.github/workflows/build-debug-apk.yml`. Se il workflow manca, crealo con il contenuto in
   fondo a questo prompt. Il progetto usa: JDK 17, Gradle Wrapper 9.7.1, compileSdk 37,
   build-tools 36.x, memoria `-Xmx4g` in `gradle.properties` (non abbassarla per mascherare
   errori; semmai documenta il problema).

2. **Crea un repository privato su GitHub** (es. `supernova-custom1-build`) con il connettore
   GitHub. Non sovrascrivere repository esistenti dell'utente; se un repo adatto è già presente
   e contiene lo stesso sorgente, riutilizzalo.

3. **Carica i sorgenti** nella radice del repository (contenuto della cartella, non lo zip come
   singolo file). Includi il workflow `.github/workflows/build-debug-apk.yml`. Mantieni licenza e
   attribuzioni upstream.

4. **Avvia la build**: esegui il workflow manuale "Build debug APK" (`workflow_dispatch`, con
   `gh workflow run build-debug-apk.yml` o il corrispettivo del connettore). Il workflow usa
   `ubuntu-latest`, Temurin JDK 17, Android SDK con `platforms;android-37.0` e
   `build-tools;36.0.0`, poi `./gradlew :app:assembleDebug --no-daemon --max-workers=2` e carica
   l'artifact `supernova-custom1-debug-apk` da `app/build/outputs/apk/debug/app-debug.apk`.

5. **Segui la run** finché non termina. In caso di errore: scarica e mostra gli ultimi log reali;
   correggi solo problemi di ambiente/impacchettamento (permessi di `gradlew`, versioni SDK,
   YAML del workflow) e ritenta al massimo due volte. Se fallisce per errori di codice, ferma il
   lavoro e riporta l'errore esatto.

6. **Scarica l'artifact**, estrai `app-debug.apk`, calcola SHA-256 e **consegnalo all'utente**
   (allegato in chat; se il connettore Google Drive è disponibile, caricalo anche nella cartella
   Drive dove si trovano gli altri APK Supernova, con nome tipo
   `Supernova v0.3.2 custom1 debug.apk`).

7. **Report finale**: link alla run e all'artifact, comandi eseguiti con esito, SHA-256, feature
   presenti nel sorgente compilato, limitazioni note (vedi sotto).

## Limitazioni da comunicare sempre

- È una **build debug** con firma diversa da quella ufficiale: non aggiorna l'installazione
  ufficiale e può richiedere la disinstallazione di quest'ultima con perdita dei dati locali.
- Il package è `com.supernova.launcher.debug`: si installa **accanto** all'ufficiale per la prova.
- Il sorgente va verificato su dispositivo reale prima di considerarlo pronto.

## Workflow da usare (`.github/workflows/build-debug-apk.yml`)

```yaml
name: Build debug APK

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Check out source
        uses: actions/checkout@v4

      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Set up Android SDK
        uses: android-actions/setup-android@v3

      - name: Install Android SDK packages
        run: |
          yes | sdkmanager --licenses
          sdkmanager --install "platforms;android-37.0" "build-tools;36.0.0" "platform-tools"

      - name: Build debug APK
        run: |
          chmod +x gradlew
          ./gradlew :app:assembleDebug --no-daemon --max-workers=2

      - name: Upload APK artifact
        uses: actions/upload-artifact@v4
        with:
          name: supernova-custom1-debug-apk
          path: app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error
```
