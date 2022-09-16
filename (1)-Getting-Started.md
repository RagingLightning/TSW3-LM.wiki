# English
## UI & First Setup
![FirstScreen](https://i.ibb.co/V9JTW6V/grafik.png)

This is how the Tool will look, when you first start it

### Folder Paths

In order to use it, you need to set two paths:
- Set Lib Dir: this sets the **Library Folder**, a Folder where all the individual liveries (`*.tsw3`) and Backups of all liveries (`backup/*.bak3`) will be. For now create an empty folder and select it.
- Set Game Dir: this is the location where the game stores all the liveries. Usually TSW3 data resides in:
   Stram: **Documents\MyGames\TrainSimWorld3**
   Epic: **Documents\MyGames\TrainSimWorld3EGS**
	 Windows Store Version is currently not supported!

Once you've done this and put a few liveries into the library, the Window will look like this:  
![ScreenWithPaths](https://i.ibb.co/D4K4BNN/grafik.png)

### Overview

The left list displays all liveries (`*.tsw3` files) which are located in the selected Library location.
Every livery is identifyable by the Name and Model set when the livery was exported.
From here, you can import them into the game using the `Import ->` button.

The right list shows all available livery slots in the game (300, unless changed in the configuration) and the installed liveries.
If you start the tool for the first time, every livery will show up as `<unnamed> for <unknown>`. This is because Dovetail Games changed the save file format in TSW3 in a way that makes it impossible for me to get the Name and Model from the saved livery. This info can be added by selecting a livery and clicking on `View/Edit Info >`.

### Livery Info Window
The Livery Info Window is a simple UI for entering Names and Models for the liveries currently in the game. When information is entered here, it is displayed in the game livery list and also exported along with a livery to allow for identification.

## Buttons

### Backup
This creates a direct 1:1 copy of the current game liveries file, allowing you to select, where to save it.

### Restore
Allows you to restore the game liveries file from a previously created Backup (`*.bak3`).

### View/Edit Info
This opens up the Livery info window so additional info can be added to game liveries such as the Name and Model.

### Import
If you have a livery in your library selected, this button will import the livery into the game and save the name and model information aswell.

**Changes are not final until the `Save` button has been clicked.**

### Export
This exports the currently selected game livery into the library. If the game livery has no Name and Model information saved, it will first open the Livery Info Window, so this information can be added. The file name is determined auutomatically, unless there is no info saved, in which case the name must be entered manually.

### Delete
Deletes the currently selected game livery and all associated Name and Model information.

**Changes are not final until the `Save` button has been clicked.**

### Save
All Changes to the game liveries are only made locally, in order to apply them, you click on this button.

### Refresh
Discards all changes made to the game liveries since the last save and reloads the game liveries.

## Configuration
### TSW3LM.json
The tool uses a configuration file called **TSW3LM.json** to save all user preferences such as Game and Library Paths. This file can be opened in any text editor and modiefied to unlock additional features (like adding more liveries and receiving dev-updates with features in stages of testing).

### LiveryInfo.json
Because the save format of liveries changes with TSW3, the **LiveryInfo.json** file is used to store Name and Model information for the liveries currently in the game. Please never change this file by hand as this can lead to undocumented behaviour with both the Livery Manager and TSW3 itself.

# German
## Oberfläche und erster Start
Beim ersten Start des Tools wird das Programmfenster wie folgt aussehen:
![Fenster bei erstem Start](https://i.ibb.co/V9JTW6V/grafik.png)

Um das Tool nutzen zu können, müssen zwei Ordnerpfade festgelegt werden:

### der Bibliotheksordner
- In diesem Ordner werden alle exportierten Lackierungen (Dateiendung: `*.tsw3`) und Sicherungen aller Lackierungen (`backup/*.bak3`) gespeichert.
- Werden heruntergeladene Lackierungen in diesem Ordner platziert, so können diese mit dem Tool in das Spiel übernommen werden.
- es empfiehlt sich, hierfür einen neuen Ordner auf dem Desktop oder in den Dokumenten zu erstellen.
- Der Bibliotheksordner wird mit einem Klick auf die Schaltfläche `Set Lib Dir` festgelegt.

### der Spielordner
- In diesem Ordner speichert das Spiel viele Daten, darunter auch die Lackierungen.
- Hierbei handelt es sich um folgende Ordner:
   Steam: **Documents\MyGames\TrainSimWorld3**
   Epic: **Documents\MyGames\TrainSimWorld3EGS**
   Die Windows-Store Version wird zurzeit nicht unterstützt!
- Der Pfad zum Spieleordner wird mit einem Klick auf die Schaltfläche `Set Game Dir` festgelegt.

Wenn alle Pfade korrekt gesetzt sind und ein paar Lackierungen in der Bibliothek liegen, sieht das Fenster aus wie hier:  
![ScreenWithPaths](https://i.ibb.co/D4K4BNN/grafik.png)

### Overview

Die linke Liste zeigt alle Lackierungen (`*.tsw3` Dateien), die im Bibliotheksordner liegen.
Jede Lackierung kann anhand des beim Export festgelegten Namen sowie Modell identifiziert werden.
Von hier kann eine ausgewählte Lackierung über die `Import ->`-Schaltfläche ins Spiel geladen werden.

Die rechte Liste beinhaltet alle verfügbaren Lackierungsslots (300, solange nichts in der Konfiguration geändert wurde) sowie die im Spiel geladenen Lackierungen.
Beim ersten Programmstart werden alle Lackierungen als `<unnamed> for <unknown>` angezeigt. Dies liegt daran, dass Dovetail Games das Speicherformat in TSW3 so verändert hat, dass es mir unmöglich ist, den Namen sowie das Modell der Lackerung aus dem Speicherstand auszulesen. Diese Infos können durch einen Klich auf `View/Edit Info >` hinzugefügt werden.

The right list shows all available livery slots in the game (300, unless changed in the configuration) and the installed liveries.
If you start the tool for the first time, every livery will show up as "<unnamed> for <unknown>". This is because Dovetail Games changed the save file format in TSW3 in a way that makes it impossible for me to get the Name and Model from the saved livery. This info can be added by selecting a livery and clicking on "View/Edit Info >".

### Fenster für Lackierungsinformationen
Das Fenster für Lackierungsinformationen ist eine simple UI, die es erlaubt, der ausgewählten Spiele-Lackierung Informationen zu Name und Modell hinzuzufügen. Wenn diese Information gesetzt wurde, so wird diese auch in der Liste angezeigt, sowie zusammen mit der Lackierung exportiert, sodass die Lackierung einfacher zu identifizieren ist.

## Schaltflächen
(die Schaltflächen `Set Lib Dir` und `Set Game Dir` sind weiter oben erklärt)

### Backup
Diese Schaltfläche erstellt eine vollständige Sicherung der im Spiel vorhandenen Lackierungen, welche an einem beliebigen Ort gespeichert werden kann.

### Restore
Diese Schaltfläche ermöglicht es, eine vorher erstellte Sicherung mit der Endung `*.bak3` wiederherzustellen.

### Import
Diese Schaltfläche importiert eine Lackierung mitsamt der Informationen zu Name und Modell aus der Bibliothek in das Spiel. Vorher muss:
- die zu importierende Lackierung in der linken Bibliotheks-Liste ausgewählt werden

**Die Änderungen sind noch nicht gespeichert, hierzu muss noch die `Save`-Schaltfläche angeklickt werden.**

### Export
Diese Schaltfläche exportiert eine Lackierung aus dem Spiel in die Bibliothek. Vorher muss:
- die zu exportierende Lackierung in der rechten Spiel-Liste ausgewählt werden

Ist für die Lackierung noch keine Information zu Name und Modell hinterlegt, so wird erst das Fenster für Lackierungsinformationen geöffnet. Wird hier keine Information angegeben, muss der Dateiname selbst festgelegt werden, andernfalls wird er automatisch bestimmt.

### Delete
Diese Schaltfläche löscht eine Lackierung aus dem Spiel. Vorher muss:
- die zu löschende Lackierung in der rechten Spiel-Liste ausgewählt werden

**Die Änderungen sind noch nicht gespeichert, hierzu muss noch die `Save`-Schaltfläche angeklickt werden.**

### Save
Alle Änderungen an den Lackierungen im Spiel werden zuerst nur 'lokal' innerhalb des Tools vorgenommen. Um Änderungen zu speichern muss diese Schaltfläche angeklickt werden.

### Reset
Verwirft alle Änderungen, die noch nicht gespeichert wurden und lädt die Spiel-Lackierungen neu.

## Konfiguration
### TSW3LM.json
Das Programm nutzt eine Konfigurationsdatei **TSW3LM.json**, in der alle Benutzerinstellungen wie die Pfade zum Spiel- und Bibliotheksordner gespeichert werden. Diese Datei kann mit jedem Textbearbeitungsprogramm geöffnet und bearbeitet werden, um so weitere Funktionen (Mehr Lackierungen oder Benachrichtigungen bei Veröffentlichung von Entwicklungsversionen mit neuen Funktionen, die getestet werden müssen) zu aktivieren.

### LiveryInfo.json
Weil das Format der Speicherstände in TSW3 geändert wurde, wird die Datei **LiveryInfo.json** dafür genutzt, Informationen zu Namen und Modell der einzelnen Lackierungen zu speichern. Diese Datei darf niemals manuell verändert werden, da dann Fehlfunktionen vom Tool sowie dem Spiel nicht ausgeschlossen werden können.