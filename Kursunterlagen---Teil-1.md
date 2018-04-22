## 1. Logge Dich ein:
a) Auf www.pythonanywhere.com cklicke auf “Log In”. Gib Deinen Username und Passwort ein.
Dein Screen sieht etwa so aus:
<br>
**BILD 1**

b) Klicke auf “Files”
<br>
**BILD 2**

c) Gib “ErsteSchritte.py” als Dateinamen ein und klicke auf “New File”.  
**BILD 3**

Das erstellt eine neue Datei. Du kannst nun Befehle in die Datei eingeben und diese speichern (“Save”) oder laufen lassen (“>>> Run”).
<br>
**BILD 4**

d) Öffne eine Konsole indem Du auf “Bash Console here” klickst. 
Das startet eine Konsole mit Python Version 3.6.
<br>
**BILD 5**
<br><br>

## 2. Der erste Befehl:
Tippe print(“Hello, world”) in die Konsole hinter dem Prompt (>>>). Drück die Enter-Taste.
```python {.line-numbers}
>>> print("Hello, world")
Hello, world
```

`print` ist ein Befehl/eine Funktion die den Input in Klammern nimmt und in der Konsole anzeigt.
Wir haben sie mit `“Hello, world”` gefüttert, daher wird der Satz in der Konsole angezeigt.

Die Konsole funktioniert immer gleich: 
Man tippt hinter dem Prompt (`>>>`) etwas ein und das Resultat erscheint darunter. Sobald ein neuer Prompt erscheint kann man einen neuen Befehl eingeben.
<br><br>

## 3. Python als Taschenrechner:
Python kann auch rechnen. Tippe die folgenden Berechnungen ein und sieh was passiert.


```python {.line-numbers}
>>> 6 + 2
8
>>> 6 - 2
4
>>> 6 * 2
12
>>> 6 / 2
3.0
>>> 7 / 2
3.5
```

Zahlen werden automatisch in Brüche umgewandelt.
<br><br>


## 4. Befehle in Dateien speichern:

**Tipp: Wenn Du etwas das Du zuvor getippt hast wiederholen möchtest, benutze die aufwärtszeigende Pfeiltaste auf Deiner Tastatur.**

Trotz dieser Abkürzung ist es auf Dauer mühsam nur mit der Konsole zu arbeiten. Jedes Mal wenn Du das Programm schliesst geht alles verloren was Du zuvor eingetippt hast. Es lohnt sich Deinen Code als Python-Datei abzuspeichern. 

Dies können wir im oberen Feld machen:
Tippe `print(“Hello, world”)` in die Datei klicke auf **“Run”**. Wieder wird `“Hello, world”` in der Konsole angezeigt.
<br>
**BILD 6**

Klicke auf **“Save”** um die Datei zu speichern. Sie ist nun im Dashboard sichtbar unter **“Files”**. Damit kannst Du Deine Arbeit jederzeit unterbrechen, das Programm schliessen, und den Code später wieder öffnen. 
<br>
**BILD 7** 
<br><br>

## 5. Kommentare

Wenn man einzelne Befehle nicht ausführen möchte kann man sie auskommentieren. Ausserdem kann man die Kommentare für Erklärungen benutzen.

```python 
# Dies ist ein Kommentar  
# print(“Hello world”)      #Der Befehl wird nicht mehr ausgeführt  
""" 
Man kann auch mehrere 
Linien auskommentieren. 
"""  
```

## 6. Variablen

Die Resultate von Befehlen kann man in Variablen speichern. Z.B. anstatt jedes Mal 3.1415926 einzutippen können wir den Wert als pi speichern: 

```python
pi = 3.1415926      # Wert ist als pi gespeichert  
2 * pi * 5          # Jedes Mal wenn wir den Wert wieder brauchen rufen wir pi auf  
kreisumfang = 2 * pi * 5    # Wir können das Resultat einer Berechnung ebenfalls als Variable speichern  
	  
# Wir können mehrere Variablen kombinieren  
a = 5  
b = 3  
c = a + b  
	  
#  Wir können auch den Wert von x verändern:  
x = 5  
x = x + 1   # => 6  
```

Für Variablennamen gelten folgende Regeln:
1. Sie müssen mit einem Buchstaben oder _ beginnen
1. Sie enthalten nur Buchstaben, Ziffern oder _

Erlaubt:    dinge3, ich_mag_dich, bAsTa <br>
Verboten:    3dinge, ich-mag-dich, $basta!

Ausserdem gibt es in Python einige Wörter die eine spezielle Bedeutung haben. Auch diese dürfen als Variablennamen nicht verwendet werden.

Beispiele:
```python
and      assert   break    del      if	elif	else	while	import	in	is	not	or
```

_Zusatzwissen:_

_Bei einfachen Datentypen enthält die Variable direkt den gespeicherten Wert (z.B. x = 5). Bei komplexeren Datentypen ist die Variable nur ein Pointer der auf den Ort in der Memory zeigt wo die Variable gespeichert ist (z.B. Listen, Dictionary)._
<br><br>

## 7. Datentypen

Python hat mehrere built-in Datentypen.

Datentyp	Beispiel	Kommentar
int
long	schuhgrösse = 38
erdbevölkerung = 7000000000	long kann mehr Ziffern enthalten als int
float	pi = 3.14159	Zahl mit Kommastellen
string	“Das ist ein String.”	Text
bool	ich_mag_schokolade = true
ich_mag_rosenkohl = false	Wahr/falsch
None	meineGiraffe = None	Nullwert, leere Variable

Man kann verschiedene Datentypen ineinander umwandeln:

```python
# int in string umwandeln  
eineZahl = 356              # int  
einString = str(eineZahl)   # string  
print(“Tage im Jahr: “ + einString) # ohne Umwandlung in string gäbe es eine Fehlermeldung
	  
# string in int umwandeln  
einString = “200”               # string  
eineZahl = int(einString)       # int  
eineZahl = int(“irgendetwas)    # error  
```

Wir haben bereits einige Operationen mit Zahlen gesehen, z.B. Addition. Hier folgen ein paar Beispiele was man mit strings alles machen kann.

```python
# Strings:  
# Probiere das direkt in der Konsole aus  
name = “Elsa”  
len(name)   # Länge = 4 Buchstaben  
name[0] # index, 1. Position = 0, => E  
name[1] # => l  
name[1:2]   # Abschnitt Position 1 – 2 => ls  
	  
# Zusammensetzen:  
info = “ die Königin aus Frozen”  
zusammengesetzt = name + info   # => Elsa die Königin aus Frozen  
print(zusammengesetzt)  
	  
print(name * 3) # Multiplikation vervielfacht den string => ElsaElsaElsa  
```
<br><br>

## 8. Input/Output von der Konsole

Manchmal möchte man den User nach einem Wert fragen. Das macht man mit dem Wort input. Durch input kriegt man den Wert den der User in die Konsole eingibt.

1.	userZahl = input('Tippe eine Zahl ein: ')     
2.	# Der Prompt ist jetzt >>>Tippe eine Zahl ein: .  
3.	# Sobald der User etwas eintippt wird das als string in userZahl gespeichert  
4.	  
5.	# Wir möchten dem User die Zahl hoch zwei zurückgeben:  
6.	eineZahl = int(userZahl)    # konvertiere den string in eine Zahl  
7.	eineZahl = eineZahl**2  # hoch zwei  
8.	print('Deine Zahl hoch zwei ist: ' +  str(eineZahl))    # konvertiere zurück in einen string und zeige das Resultat an  




```python {.line-numbers} ```