# FieldNotes per Android

## Italiano

**FieldNotes** è un'app per prendere appunti sul campo durante survey etnografiche e archeologiche. Questa è la versione Android; esiste anche una versione per iPhone.

### Installazione

1. Apri la pagina delle [release](https://github.com/enzococca/fieldnotes-android-releases/releases/latest) e scarica `FieldNotes-X.Y.Z.apk` (l'ultima versione).
2. Consenti l'installazione da origini sconosciute per il browser o il gestore file che stai usando, quando Android lo richiede.
3. Apri il file scaricato e installa.

### Aggiornamenti

Se l'opzione è attiva, l'app controlla questo repository al massimo una volta al giorno e ti avvisa quando c'è una nuova versione. Puoi disattivarla in Impostazioni → Info → "Controlla aggiornamenti automaticamente". Il controllo non invia alcun dato personale né del dispositivo. La versione 0.4.0 non ha il controllo degli aggiornamenti: va aggiornata a mano una sola volta, installando la 0.5.0 o successiva.

### Build di prova (debug)

Se hai installato una build di prova o di test, va disinstallata prima di installare questa versione, perché la firma è diversa. Disinstallando si perdono i dati locali: prima esportali come pacchetto `.fieldnotes`.

### Certificato

SHA-256 del certificato di firma:

`b4346e4a4e68259f033266c39c16d0d0468e0dc02ab55a517173ac4f9443f03d`

Puoi verificarlo con `apksigner verify --print-certs FieldNotes-X.Y.Z.apk`.

---

## English

**FieldNotes** is a field-notes app for ethnographic and archaeological surveys. This is the Android version; an iPhone version is also available.

### Installation

1. Open the [releases](https://github.com/enzococca/fieldnotes-android-releases/releases/latest) page and download `FieldNotes-X.Y.Z.apk` (the latest version).
2. Allow installing from unknown sources for the browser or file manager you are using, when Android asks.
3. Open the downloaded file and install it.

### Updates

When the option is on, the app checks this repository at most once a day and notifies you when a new version is available. You can turn it off in Settings → About → "Check for updates automatically". The check sends no personal or device data. Version 0.4.0 has no update check: it must be updated by hand once, by installing 0.5.0 or later.

### Debug / test builds

If you installed a debug or test build, uninstall it before installing this version, because the signature is different. Uninstalling removes local data: export it first as a `.fieldnotes` package.

### Certificate

SHA-256 of the signing certificate:

`b4346e4a4e68259f033266c39c16d0d0468e0dc02ab55a517173ac4f9443f03d`

You can check it with `apksigner verify --print-certs FieldNotes-X.Y.Z.apk`.
