# Wiederherstellung anhand eines Backups

Um deine Instanz wiederherzustellen, brauchst du die Dateien in [deinem *originals* Ordner](https://docs.photoprism.app/getting-started/docker-compose/#photoprismoriginals) und eine Kopie der Index-Datenbank. Wir empfehlen außerdem, [eine Sicherungskopie](./index.md) des Ordners [*storage*](https://docs.photoprism.app/getting-started/docker-compose/#photoprismstorage) anzulegen, damit du keine Thumbnail- oder Sidecar-Dateien neu erstellen musst und deine Sicherungskopie die komplette Konfiguration enthält:

- Wenn du eine Sicherungskopie deiner Ordner *storage* und *originals* hast, ist es am einfachsten, zuerst diese Ordner wiederherzustellen und dann den Befehl restore auszuführen, falls du MariaDB oder eine andere externe Datenbank verwendest
- Andernfalls musst du zusätzlich einen [kompletten Rescan deiner Bibliothek](../../user-guide/library/originals.md) durchführen, um fehlende Sidecar- und Thumbnail-Dateien wiederherzustellen
- Einige der Metadaten und deine Alben können auch [aus YAML-Sidecar-Dateien](export.md) wiederhergestellt werden, selbst wenn du keine Kopie der Indexdatenbank hast, es sei denn, du hast [diese Funktion deaktiviert](https://docs.photoprism.app/getting-started/config-options/#feature-flags)

## Restore Command

Um den Index aus einem bestehenden MariaDB- oder SQLite-Dump wiederherzustellen, kannst du den folgenden Befehl ausführen:
```
docker compose exec photoprism photoprism restore -i -f
```

Wenn du Podman auf einer Red Hat-kompatiblen Linux-Distribution verwendest:

```
podman-compose exec photoprism photoprism restore -i -f
```

Dadurch wird der Backup-Ordner automatisch nach dem neuesten Index-Dump durchsucht und dieser wiederhergestellt. Ein benutzerdefinierter Backup-Basis-Ordner kann mit [`PHOTOPRISM_BACKUP_PATH`](https://docs.photoprism.app/getting-started/config-options/#backup) konfiguriert werden.

Lass das `-f`-Flag weg, um das Überschreiben eines bestehenden Index zu verhindern. Wie beim Backup-Befehl kannst du auch einen bestimmten Dateinamen für den Dump als Argument angeben:

```
docker compose exec photoprism photoprism restore -i [filename]
```

### Komprimierte Backups

Backups früherer Tage werden [automatisch komprimiert](index.md) und können wie alle anderen wiederhergestellt werden. Wenn du ein bestimmtes davon wiederherstellen möchtest, gib den vollständigen Namen einschließlich `.gz` an:

```
docker compose exec photoprism photoprism restore -i -f /photoprism/storage/backup/mysql/[YYYY-MM-DD_hhmmss].sql.gz
```

Versionen vor dem [23. Dezember 2026](https://docs.photoprism.app/release-notes/#december-23-2026) können keine komprimierten Backups wiederherstellen. Falls du zu einer älteren Version zurückkehren musst, entpacke das Backup zuerst und stelle dann die `.sql`-Datei wieder her. Mit `-k` bleibt die komprimierte Datei erhalten:

```
docker compose exec photoprism gunzip -k /photoprism/storage/backup/mysql/[YYYY-MM-DD_hhmmss].sql.gz
```

Das Unterverzeichnis heißt `mysql` für MariaDB und `sqlite3` für SQLite. Wenn du für *storage* ein Docker-Volume verwendest, kann der Backup-Ordner auch `backups` statt `backup` heißen. Mit `photoprism show config` kannst du dir den aktuellen `backup-database-path` anzeigen lassen.

### Was wiederhergestellt wird

Wenn die Datenbank wiederhergestellt wird, werden auch alle Benutzerkonten und Passwörter wiederhergestellt. Wenn du dein Passwort geändert hast, musst du dich also mit dem alten Passwort anmelden.

!!! tldr ""
    Beachte, dass unsere Anleitungen jetzt standardmäßig den neuen Befehl `docker compose` verwenden. Wenn dein Server diesen Befehl noch nicht unterstützt, kannst du trotzdem `docker-compose` verwenden.

## MariaDB Server Migration

Detaillierte Informationen darüber, wie du deine MariaDB-Datenbank auf einen anderen Server oder eine andere virtuelle Maschine verschieben kannst, findest du im Abschnitt [Server-Migration](https://docs.photoprism.app/getting-started/troubleshooting/mariadb/#server-migration) in unserem [MariaDB-Fehlerbehebungsleitfaden](https://docs.photoprism.app/getting-started/troubleshooting/mariadb/).

[Erfahre mehr ›](https://docs.photoprism.app/getting-started/troubleshooting/mariadb/#server-migration)
