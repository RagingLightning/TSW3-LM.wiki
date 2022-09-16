# English
**To use command line options, you Shift+Right click on some empty space in the explorer window of the folder where TSW3LM.exe is, select either `Open Command Prompt here` or `Open Powershell here` and type in:**
`.\TSW3LM.exe ` **followed by the options**

Example in Powershell:
`PS C:\...\TSW3LM_v0.1.0> .\TSW3LM.exe -maxGameLiveries 300`

Here is an overview of all available command line options

## -help / -?
Shows an overwiew of all command line options, just like this wiki

## -reset
Resets all settings to their default, in case you messed something up

## -debug
Enables more detailed debug logging useful for error-tracking. It will create an additional log file TSW2LM_debug.log in the current working directory

## -noUpdate <true|false>
Toggle automatic update check on startup

## -devUpdates <true|false>
Toggle automatic update checking for development versions.

These are used for me to test new, undocumented, experimental features which may corrupt your liveries, always back up your liveries before running a dev build. If you want to help me with testing new features, this is the way to do so.

## -maxGameLiveries <count>
Change the number of in-game liveries the tool supports.

Any numer lower than 300 will reset the number of liveries to 300 (the default value).

# German
**Um diese Optionen zu nutzen, auf einen leeren Bereich im Explorer-Fenster des Ordners, in dem sich die TSW3LM.exe befindet mit der rechten Maustaste bei gedrückter Umschalt/Shift-Taste klicken. Im Kontextmenü `Eingabeaufforderung/Powershell hier öffnen` auswählen. In dem Fenster `.\TSW3LM.exe` gefolgt von den Optionen eingeben und Enter drücken**

Beispiel in der Powershell: `PS C:\...\TSW3LM_v0.1.0> .\TSW3LM.exe -maxGameLiveries 300`

Eine Übersicht über alle verfügbaren Optionen:

## -help / -?
Zeigt eine Übersicht über alle Optionen (auf Englisch) an, exakt wie dieses Wiki

## -reset
Setzt alle Einstellungen auf Standardwerte zurück, hilfreich, wenn das Tool mal nicht funktioniert.

## -debug
Aktiviert detailiertes Logging, hilfreich, um Fehler im Programm zu finden. Der Log wird in einer Datei `TSW2LM_debug.log` im aktuellen Arbeitsverzeichnis gespeichert.

## -noUpdate <true|false>
Schaltet die Update-Überprüfung aus bzw. wieder ein

## -devUpdates <true|false>
Schaltet die Update-Überprüfung für Entwicklungsversionen ein bzw. wieder aus

Entwicklungsversionen helfen mir, neue, nicht dokumentierte, ungetestete Funktionen ausgiebig zu testen. Stelle sicher, dass eine Sicherung der Lackierungen existiert, bevor ein Dev-Build ausgeführt wird.

## -maxGameLiveries <ANZAHL>
Verändert die Anzahl an Lackierungen, die das Tool verwaltet.

Wird eine Zahl angegeben, die geringer ist als 300, so wird die Anzahl auf 300 (den Standardwert) zurückgesetzt.