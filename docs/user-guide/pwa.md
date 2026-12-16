# Mobile App (PWA) #

PhotoPrism stellt derzeit keine native App zur Verfügung, die über einen App Store installiert werden kann. Es gibt jedoch viele [kompatible Apps](https://www.photoprism.app/partners/), und du kannst unsere Progressive Web App (PWA) ganz bequem auf deinem Desktop oder Smartphone installieren, um ein nahezu app-ähnliches Erlebnis zu haben.

!!! info ""
    Du kannst die PWA auf deinem Handy, Tablet oder Computer installieren.

## Installations Voraussetzungen

Die Kompatibilität unserer PWA wurde mit Apple Safari und Google Chrome getestet, aber auch andere moderne Browser wie Firefox oder Microsoft Edge können grundsätzlich kompatibel sein.

!!! note ""
    Wenn du PhotoPrism selbst hostest, musst du sicherstellen, dass die [Site-URL richtig konfiguriert ist](https://docs.photoprism.app/getting-started/config-options/#site-information). Außerdem müssen PWAs auf einer eigenen Domain mit HTTPS gehostet werden, damit sie installiert werden können. Wenn das nicht möglich ist, kannst du immer noch "Verknüpfung erstellen...", "Zum Startbildschirm hinzufügen..." oder eine ähnlich benannte Aktion aus dem Browsermenü wählen, um die App über deinen Startbildschirm zugänglich zu machen.

## Schritt für Schritt Anleitung
=== "iOS/Safari"

    1. Öffne PhotoPrism im Browser deines Geräts (auf iOS, in Safari)
    2. Klicke :material-export-variant: (ab iOS 26 musst du eventuell zuerst das Menü neben der Adressleiste öffnen und auf *Teilen* tippen)

        ![Screenshot](img/ios-1.jpg){: style="width:35%" class="shadow"}

    3. Klicke *Add to Home Screen*

        ![Screenshot](img/ios-2.jpg){: style="width:35%" class="shadow"}

    4. Wähle einen Namen und klicke *Add* (lasse ab iOS 26 *Als Web-App öffnen* aktiviert, da das Symbol PhotoPrism sonst im Browser öffnet)

        ![Screenshot](img/ios-3.jpg){: style="width:35%" class="shadow"}

    5. PhotoPrism ist jetzt auf deinem Startbildschirm verfügbar.

        ![Screenshot](img/ios-4.jpg){: style="width:35%" class="shadow"}

    !!! info "iOS Original-Format beim Upload beibehalten"
        iOS kann Fotos und Videos in ein besser kompatibles Format umwandeln, **bevor** sie über Safari oder die PhotoPrism‑PWA hochgeladen werden. In diesem Fall erhält und speichert PhotoPrism bereits konvertierte Dateien.

        Um das Original-Format beim Upload beizubehalten:

        - Öffne im iOS‑Fotowähler das Drei‑Punkte‑Menü (…) → *Optionen* und stelle **Format** von **Automatisch** auf **Aktuell**, damit deine Originaldateien erhalten bleiben.
        - Alternativ kannst du spezielle Sync‑Apps wie [PhotoSync](sync/mobile-devices.md#photosync-verwenden) verwenden, die Dateien im Original-Format per WebDAV hochladen können.

=== "Android/Firefox/Chrome"

    1. Öffne PhotoPrism im Browser deines Geräts
    2. Klicke :material-dots-vertical:

        ![Screenshot](img/android-1.jpg){: style="width:35%" class="shadow"}

    3. Klicke *Install app*

        ![Screenshot](img/android-install-app.jpg){: style="width:35%" class="shadow"}

    4. Wähle einen Namen und klicke *Add*

        ![Screenshot](img/android-3.jpg){: style="width:35%" class="shadow"}
