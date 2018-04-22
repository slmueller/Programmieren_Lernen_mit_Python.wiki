Mit dem was Du im Kurs gelernt hast kannst Du weitere kleine Projekte verwirklichen.

Wir haben hier zwei Ideen zusammengestellt. Für alle gibt es fertigen Beispiel-Code. Du kannst entweder versuchen die Aufgabe selber zu programmieren, oder versuchen den Code zu verstehen. Viel Spass!
<br><br>


### Zusatzwissen: Bibliotheken einbinden
Mittels `import` kannst Du Bilbiotheken in Deinem Code nutzen. Eine Bibliothek enthält Python-Code den jemand anderes programmiert hat und für alle verfügbar gemacht hat. Mehr darüber hier.
<br><br>
Beispiel: <br>
`import datetime    #importiere die Bibliothek datetime`<br>
`import time from sleep    #importiere die Funktion time aus der Bibliothek sleep`
<br><br><br>


### Projekt 2 – Ist es draussen dunkel?
Erstelle ein Programm das die aktuelle Uhrzeit nimmt und berechnet ob es draussen gerade dunkel oder hell ist. Der User muss also nicht mal mehr die Vorhänge aufmachen. Ein ähnliches Projekt [existiert tatsächlich](https://itunes.apple.com/gb/app/is-it-dark-outside/id336536208?mt=8) im Appstore.

Wenn Du möchtest kannst Du das Programm so abändern, dass es den User fragt wie spät es ist.

**Tipp 1:**
Importiere die Bibliothek time. Die jetztige Uhrzeit kriegst Du durch den Befehl **zeit_jetzt = time.localtime()**. Den Monat und die Stunde kriegst Du durch **zeit_jetzt.tm_mon** und **zeit_jetzt.tm_hour**. 

**Tipp 2:** 
Speichere die Sonnenuntergangs- und Sonnenaufgangszeiten für jeden Monat in 2 separaten Dictionnaires.

[Link zum Beispielcode](https://github.com/slmueller/Programmieren_Lernen_mit_Python/blob/master/Projekt2_IstEsDraussenDunkel.py), Quelle: [usingpython.com](usingpython.com)

<br><br><br>


### Projekt 3: Wecker
•	Der User kann eingeben wieviele Minuten er schlafen will. Ist die Zeit abgelaufen läutet der Wecker fünf mal.
•	Vorwissen: if-conditions, loops, Bibliotheken
•	Beispielcode: abgeändert von https://code.activestate.com/recipes/579117-simple-command-line-alarm-clock-in-python/
•	Tested: works with PythonAnywhere.com

#inspired by: Vasudev Ram - http://www.dancingbison.com
from time import sleep

print("This is an alarm clock. Use Ctrl + C to abort it.")
userEntry = input("How many minutes do you want to sleep? E.g. 10 \n>")

minutes = int(userEntry)

#Unit: Plural or singular?
if minutes == 1:
    unit = " minute"
else:
    unit = " minutes"

#Convert to seconds
seconds = minutes * 60

if minutes > 0:
    print("Sleeping for " + str(minutes) + unit)
    sleep(seconds)  #makes the system wait for x seconds
print("Wake up")
for i in range(5):
    print(chr(7))   #prints the bell character --> rings 5 times
    sleep(1)

# EOF
