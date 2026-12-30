# Erstellen und Teilen von Album Links #

Geheime Links ermöglichen es, [manuell erstellte Alben](../organize/albums.md) sowie ausgewählte [Ereignisse](../organize/moments.md), [Monate](../organize/calendar.md), Regionen oder [Ordner](../organize/folders.md) mit deinen Liebsten zu teilen. Du kannst für jedes Album mehrere Links erstellen und optional ein Ablaufdatum festlegen. Für die Verwendung der Links ist zwar keine Registrierung erforderlich, aber [das Teilen von Alben mit Benutzern, die ein Konto haben](../users/sharing.md) ist auf diese Weise ebenfalls möglich.

Wenn du ein Album teilst, sind als privat markierte Bilder für andere nicht sichtbar. Nicht private Bilder können angesehen und heruntergeladen, aber ihre Metadaten nicht geändert werden.

Das Albumcover wird zusammen mit dem Album geteilt. Wenn du das Cover [selbst ausgewählt](../organize/albums.md#cover-andern) hast, bleibt es für alle mit Zugriff auf das Album sichtbar, bis du ein anderes auswählst, auch wenn du das Bild als privat markierst.

Links gehören zu den geteilten Inhalten, nicht zu dem Konto, mit dem sie erstellt wurden: Sie funktionieren, bis sie ablaufen oder gelöscht werden, unabhängig davon, was mit diesem Konto geschieht.

![Screenshot](img/link-card-2503-german.jpg){ class="shadow" }

!!! info ""
    Wenn Link-Besucher auf den Standort eines Fotos klicken, können sie die Fotos des freigegebenen Albums in der Kartenansicht betrachten.

![Screenshot](img/link-places-2503-german.jpg){ class="shadow" }

Durch klicken auf :material-power: können Link-Besucher ihre Sitzung beenden.

## Freigabelink erstellen ##
=== "Kontext-Menü"
     1. Gehe zu *Alben* / *Ereignisse* / *Kalender* / *Regionen* / *Ordner*
     2. Selektiere das Album, das du teilen möchtest
     3. Öffne das Kontext-Menü
     4. Klicke :material-share-variant:

    ![Screenshot](img/share-menu-2503-german.jpg){ class="shadow" }

=== "Album-Suchleiste"
     1. Gehe zu *Alben* / *Ereignisse* / *Kalender* / *Regionen* / *Ordner*
     2. Öffne das Album, das du teilen möchtest
     3. Klicke :material-dots-vertical:
     4. Klicke :material-share-variant:

      ![Screenshot](img/share-toolbar-2503-german.jpg){ class="shadow" }

Dann

5. Klicke :material-chevron-down: um die *Link Details* zu öffnen
6. Setze den *Code* und das *Ablaufdatum*
7. Klicke *Speichern*

    ![Screenshot](img/share-dialog-add-2503-german.jpg){ class="shadow" }

8. Kopiere den Link, indem du auf ihn klickst

    ![Screenshot](img/share-dialog-copy-2503-german.jpg){ class="shadow" }

9. Teile ihn mit deinen Freunden

!!!tip "Mehrere Alben über einen Link teilen"
    Du kannst mehrere Alben über denselben Link teilen, indem du den gleichen Code verwendest.

!!!tip ""
    Du kannst zusätzliche Links mit unterschiedlichen Codes und Ablaufdaten erstellen, indem du auf :material-link-plus: klickst

!!! info "Ablaufdatum"
    Das Ablaufdatum bestimmt, wie lange ein Link zum Öffnen der freigegebenen Inhalte verwendet werden kann, und nicht, wie lange die damit gestarteten Sitzungen gültig sind. Wie beim [Löschen eines Links](#freigabelink-loschen) werden Sitzungen, die Besucher bereits gestartet haben, durch das Ablaufen nicht beendet, wobei der Zugriff auf die freigegebenen Inhalte schon vor der Sitzung enden kann.

## Freigabelink löschen ##

1. Gehe zu *Alben*
2. Klicke auf :material-share-variant: auf dem Albumcover

    ![Screenshot](img/share-delete-1-2503-german.jpg)

3. Klicke :material-chevron-down:
4. Klicke :material-delete:

     ![Screenshot](img/share-delete-2-2503-german.jpg)

!!! info ""
    Ein gelöschter Link kann nicht mehr verwendet werden, um die freigegebenen Inhalte zu öffnen. Sitzungen, die Besucher bereits gestartet haben, werden dadurch nicht beendet, da eine Sitzung weitere Alben umfassen kann, die noch freigegeben sind. Diese Sitzungen laufen gemäß den [Sitzungseinstellungen](https://docs.photoprism.app/getting-started/config-options/#authentication) ab, und Besucher können sie jederzeit durch Klicken auf :material-power: beenden. Admins können aktive Sitzungen außerdem in [PhotoPrism® Plus](https://www.photoprism.app/editions/#compare) und Pro unter [*Einstellungen > Benutzer > Sessions*](../users/index.md#sitzungen-verwalten) anzeigen und löschen, oder in allen Editionen mit dem Befehl [`photoprism auth`](../users/cli.md#sessions-verwalten).
