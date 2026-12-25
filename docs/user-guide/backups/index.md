# Backup Erstellen

Ein Backup von PhotoPrism sollte mindestens die Dateien in [deinem *originals* Ordner](https://docs.photoprism.app/getting-started/docker-compose/#photoprismoriginals) und eine Kopie der Indexdatenbank enthalten. Wir empfehlen außerdem, eine Sicherungskopie des [*storage* Ordners](https://docs.photoprism.app/getting-started/docker-compose/#photoprismstorage) zu erstellen, damit du keine Thumbnail- oder Sidecar-Dateien neu erstellen musst und deine Sicherungskopie die komplette Konfiguration enthält.

!!! tldr ""
    Der einfachste Weg, ein vollständiges Backup zu erstellen, besteht darin, zunächst den Backup-Befehl auszuführen, um einen Datenbank-Dump zu erstellen, wie unten beschrieben.
    Erstelle dann ein Backup deiner "*originals*"- und "*storage*"-Ordner mit einem beliebigen handelsüblichen Dateibackup-Programm.

## Automatische Backups

Standardmäßig erstellt PhotoPrism ab Version [PhotoPrism 240523-923ee0cf7](https://docs.photoprism.app/release-notes/#may-23-2024) automatisch tägliche Datenbanksicherungen für dich. Aufbewahrt werden die 7 neuesten Backups, das jeweils neueste Backup der letzten 7 Tage mit Backups und alle Backups des aktuellsten Tages. Backups früherer Tage werden zu `.sql.gz`-Dateien komprimiert. Der Zeitplan, die Art der Backups und die Anzahl der aufzubewahrenden Backups können in der [Konfiguration geändert werden](https://docs.photoprism.app/getting-started/config-options/#backup).

Wenn du mehrere Backups pro Tag erstellst, gilt `PHOTOPRISM_BACKUP_RETAIN` für alle, auch für manuell erstellte ohne eigenen Dateinamen. Bei einem Wert von `14` und zwei Backups pro Tag bleiben zum Beispiel beide Backups der letzten 7 Tage erhalten sowie das jeweils neueste Backup der 7 Tage davor. Tage ohne Backups zählen nicht mit.

Fällt der freie Speicherplatz unter den mit `PHOTOPRISM_STORAGE_FREE` [konfigurierten Schwellwert](../library/originals.md#schwellwert-freier-speicherplatz), werden geplante Backups übersprungen und der Backup-Befehl meldet einen Fehler. Ein mit `PHOTOPRISM_FILES_QUOTA` festgelegtes Speicherlimit wirkt sich nicht auf Backups aus.

Wir empfehlen, dass du manuell eine vollständige Sicherung aller Dateien erstellst, einschließlich deiner Konfiguration und Indexdatenbank, bevor du eine [Servermigration](#mariadb-server-migration) startest oder andere größere Änderungen vornimmst.

## Backup Command
Du kannst folgenden Befehl in einem Terminal ausführen, um ein Datenbank-Backup von MariaDB oder Sqlite zu erstellen:

```
docker compose exec photoprism photoprism backup -i -f
```

Wenn du Podman auf einer Red Hat-kompatiblen Linux-Distribution verwendest:

```
podman-compose exec photoprism photoprism backup -i -f
```

Standardmäßig wird ein Backup in einem treiberspezifischen Unterordner erstellt, also z.B. in `storage/backup/mysql/[JJJJ-MM-TT_hhmmss].sql` oder `storage/backup/sqlite3/[JJJJ-MM-TT_hhmmss].sql`. Lass das `-f` Flag weg, wenn du keine bestehende Datei gleichen Namens überschreiben willst. Ein benutzerdefinierter Backup-Basis-Ordner kann mit [`PHOTOPRISM_BACKUP_PATH`](https://docs.photoprism.app/getting-started/config-options/#backup) konfiguriert werden.

Alternative Möglichkeiten zur Erstellung von SQL-Dumps aus SQLite findest du in unserer [erweiterten Backup-Anleitung](https://docs.photoprism.app/getting-started/advanced/backups/#sqlite-backups).

Um für ein einzelnes Backup einen anderen Ordner zu verwenden, gib ihn mit `--database-path` an. Er wird erstellt, falls er nicht existiert. Ist er nicht beschreibbar, schlägt der Befehl fehl.

### Eigene Dateinamen

Du kannst einen eigenen Dateinamen als Argument angeben, um den Dump in einer Datei deiner Wahl zu speichern. Verwende `-f`, wenn du eine bestehende Datei überschreiben möchtest:

```
docker compose exec photoprism photoprism backup -i my_custom_dump.sql
```

Wenn du nur einen Dateinamen übergibst, wird die Datei im aktuellen Arbeitsverzeichnis innerhalb des Containers angelegt, üblicherweise also in `/photoprism/`. Um den Dump stattdessen im Standard-Backup-Verzeichnis abzulegen:

```
docker compose exec photoprism photoprism backup -i /photoprism/storage/backup/mysql/my_custom_dump.sql
```

Du kannst außerdem `-` als Dateinamen verwenden, um den SQL-Dump nach [stdout](https://docs.photoprism.app/getting-started/advanced/backups/) zu schreiben.

!!! tldr ""
    Beachte, dass unsere Anleitungen jetzt standardmäßig den neuen Befehl `docker compose` verwenden. Wenn dein Server diesen Befehl noch nicht unterstützt, kannst du trotzdem `docker-compose` verwenden.

## Wichtige Ordner

### Originals

Der Ordner [*originals*](https://docs.photoprism.app/getting-started/docker-compose/#photoprismoriginals) enthält deine originalen Foto- und Videodateien. Du kannst diesen Ordner mit einem Standard-Dateisicherungsprogramm sichern und wiederherstellen, wenn du das noch nicht eingerichtet hast.

[Erfahre mehr ›](folders.md#originals)

### Storage

SQLite-, Config-, Cache-, Thumbnail- und Sidecar-Dateien werden im Ordner [*storage*](https://docs.photoprism.app/getting-started/docker-compose/#photoprismstorage) gespeichert. Wie beim *originals* Ordner hängt der genaue Pfad auf deinem Computer [von deiner Konfiguration ab](https://docs.photoprism.app/getting-started/config-options/#storage).

Wir empfehlen dir, auch diesen Ordner zu sichern, damit du die Vorschaubilder nicht neu erstellen musst und eine vollständige Sicherung deiner Konfiguration hast. Dafür kannst du ein beliebiges Standardprogramm zur Dateisicherung verwenden.

[Erfahre mehr ›](folders.md#storage)

### Database
Wenn du [MariaDB](https://docs.photoprism.app/getting-started/troubleshooting/mariadb) oder [einen anderen dedizierten Datenbankserver](https://docs.photoprism.app/getting-started/faq/#should-i-use-sqlite-mariadb-or-mysql) anstelle von [SQLite](https://docs.photoprism.app/getting-started/troubleshooting/sqlite) verwendest, werden die Daten in einem separaten *Datenbank*-Ordner gespeichert, dessen Speicherort von [deiner Konfiguration abhängt](https://docs.photoprism.app/getting-started/docker-compose/#database).

## MariaDB Server Migration

Detaillierte Informationen darüber, wie du deine [MariaDB-Datenbank](#database) auf einen anderen Server oder eine andere virtuelle Maschine verschieben kannst, findest du im Abschnitt [Server-Migration](https://docs.photoprism.app/getting-started/troubleshooting/mariadb/#server-migration) in unserem [MariaDB-Fehlerbehebungsleitfaden](https://docs.photoprism.app/getting-started/troubleshooting/mariadb/).

[Erfahre mehr ›](https://docs.photoprism.app/getting-started/troubleshooting/mariadb/#server-migration)
