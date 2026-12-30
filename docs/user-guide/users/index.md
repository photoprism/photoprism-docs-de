# Benutzer verwalten

!!! example ""
    [PhotoPrism® Plus](https://www.photoprism.app/editions/#compare) verfügt zusätzlich zum in allen Editionen enthaltenen [Command-Line Interface](cli.md) über ein Admin-Web-UI zum Verwalten von Nutzern und Sitzungen.
    Wenn du [PhotoPrism® Pro](https://www.photoprism.app/teams/#compare) verwendest, findest du weitere Informationen unter [Managing User Accounts](https://www.photoprism.app/pro/kb/roles/) in der Pro Knowledge Base.

Du kannst Benutzerkonten hinzufügen, bearbeiten und löschen, indem du als [Admin](roles.md#admin) zu *Einstellungen > Benutzer* navigierst:

![Screenshot](img/users-2503-german.jpg){ class="shadow" }

## Neuen Benutzer hinzufügen

![Screenshot](img/users-add-2503-german.jpg){ class="shadow" }

Benutzernamen neuer Konten dürfen nur Standard-ASCII-Zeichen enthalten, Buchstaben mit Akzenten und nicht-lateinische Schriften werden also nicht akzeptiert. Bestehende Konten behalten ihre Namen.

## Benutzer Details bearbeiten

![Screenshot](img/users-edit-2503-german.jpg){ class="shadow" }

Der Schalter *MCP* neben *WebDAV* legt fest, ob ein Konto über [MCP](https://docs.photoprism.app/developer-guide/api/mcp/#authorization) KI-Assistenten erlauben kann, die Bibliothek zu durchsuchen. Er ist für Rollen, die MCP verwenden dürfen, standardmäßig aktiviert und hat keine Wirkung, wenn MCP [für alle Benutzer deaktiviert](https://docs.photoprism.app/getting-started/config-options/#feature-flags) ist.

Nur [Super-Admins](roles.md#admin) können [den Authentifizierungs-Provider](cli.md#optionen) eines Kontos über die Weboberfläche ändern, ausgenommen von ihrem eigenen Konto, damit sie sich nicht versehentlich selbst aussperren, indem sie ihn z. B. auf "none" setzen.
## Passwörter ändern

Super-Admins können das Passwort eines Nutzers zurücksetzen, während normale Admins Passwörter nur ändern können, wenn sie das aktuelle Passwort kennen.

![Screenshot](img/users-change-pw-2503-german.jpg){ class="shadow" }

## Benutzer löschen

![Screenshot](img/users-delete-2503-german.jpg){ class="shadow" }

Wenn du einen Benutzer löschst, wird das Konto auf allen Geräten abgemeldet, einschließlich seiner App-Passwörter, und deaktiviert. Der Kontodatensatz bleibt absichtlich erhalten, damit Änderungen nachvollziehbar bleiben und weil Bilder, Alben, Links und Protokolle weiterhin darauf verweisen können. Außerdem verhindert er, dass Benutzer, deren Konto von einem Admin gelöscht wurde, durch erneutes Registrieren wieder Zugriff erhalten, zum Beispiel mit [OpenID Connect](https://docs.photoprism.app/getting-started/advanced/openid-connect/#deleting-accounts), und ermöglicht es Admins, das Konto [wiederherzustellen](cli.md#geloschtes-konto-wiederherstellen). Vom Benutzer hochgeladene Bilder werden nicht gelöscht. [Links](../share/index.md), die der Benutzer erstellt hat, funktionieren weiterhin, bis sie ablaufen oder gelöscht werden.

Wenn du als Super-Admin einen Benutzer mit dem *Benutzernamen* eines gelöschten Kontos hinzufügst, wird dieses Konto ohne Rückfrage wiederhergestellt, einschließlich Profil und persönlicher Einstellungen. Die Angaben, die du dabei machst, zum Beispiel Rolle, E-Mail-Adresse und Authentifizierung, ersetzen die bisherigen. Normale Admins erhalten eine Fehlermeldung, wenn sich dadurch das Passwort oder die Authentifizierung des Kontos ändern würde. Wähle für eine andere Person stattdessen einen anderen *Benutzernamen*.

## Sitzungen verwalten

Du kannst aktive Sitzungen anzeigen und löschen, indem du als [Admin](roles.md#admin) zu *Einstellungen > Benutzer > Sessions* navigierst:

![Screenshot](img/sessions-2503-german.jpg){ class="shadow" }

Um Sitzungsdetails anzuzeigen, klicke auf :material-magnify:.
Um eine Sitzung zu löschen klicke :material-delete:.

!!! info ""
    Wenn sich das Passwort oder eine Zugriffseinstellung eines Kontos ändert, z.B. die Rolle, beendet PhotoPrism dessen andere Anmeldesitzungen und trennt verbundene Apps. [App-Passwörter](client-credentials.md#app-passworter) und [Access-Token](client-credentials.md#access-token) bleiben gültig und können separat gelöscht werden.
