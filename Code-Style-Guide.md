## Allgemeine Formatierung  
1. Wir verwenden Klammern im [Allman-Style](https://de.wikipedia.org/wiki/Einr%C3%BCckungsstil), wobei jede Klammer in einer neuen Zeile beginnt. Ein einzeiliger Anweisungsblock kann ohne geschweifte Klammern auskommen, aber der Block muss auf seiner eigenen Zeile richtig eingerückt sein und darf nicht in andere Anweisungsblöcke geschachtelt sein, die geschweifte Klammern verwenden.  
Die Klammern können automatisch mit Visual Studio formatiert werden (auch im Nachhinein) gehe dazu auf:   
**Tools > Options > Text Editor > [Language, C#] > Formatting > New Lines** und hake alle Boxen an.  

**Tastenkürzel zur neu Formatierung:**  
**Ctrl+E, Ctrl+D**: neu Formatierung des gesamten Dokuments.  
**Ctrl+E, Ctrl+F**: neu Formatierung des ausgewählten Code-Fragments.  
```c#
if (someExpression)     
{     
   DoSomething();     
   DoAnotherThing();     
}     
else     
   DoSomethingElse();  
for (int i = 0; i < 100; ++i)  
    DoSomething(i);  
```
2. Einzeilige-Property-Anweisungen können geschweifte Klammern haben, die auf derselben Zeile beginnen und enden. Dies sollte nur für einfache Property-Anweisungen verwendet werden. Fügen Sie vor und nach den geschweiften Klammern ein Leerzeichen ein.
```c#
public class Foo
{
   int bar;

   public int Bar
   {
      get { return bar; }
      set { bar = value; }
   }
}
```
3. **Vermeiden** Sie mehr als eine leere Zeile zu jeder Zeit.  

**Beispiel für die Verwendung von Leerzeichen**
```c#
Console.In.Read(myChar, 0, 1);  // Richtig
Console.In.Read(myChar,0,1);    // Falsch

CreateFoo(myChar, 0, 1)         // Richtig
CreateFoo( myChar, 0, 1 )       // Falsch

CreateFoo()                     // Richtig
CreateFoo ()                    // Falsch

int x = dataArray[index];       // Richtig
int x = dataArray[ index ];     // Falsch

while (x == y)                  // Richtig
while(x==y)                     // Falsch

if (x == y)                     // Richtig
if (x==y)                       // Falsch

++i;                            // Richtig
++ i;                           // Falsch

for (int i = 0; i < 100; ++i)   // Richtig
for (int i=0 ; i<100 ; ++i)     // Falsch
```
4. **Catch Blöcke sind NIEMALS leer! Fehler werden bereinigt oder ausgegeben!**

```c#
try
{
	//Some buggy code
}
catch(Exception ex)
{
	//fix error, throw ex or output ex;
}
```
5. Verwendete **kein Console.WriteLine()** im Unity-Projekt verwendet stattdessen [Debug.Log()](https://docs.unity3d.com/ScriptReference/Debug.Log.html);  
```c#
Debug.Log("SomeErrorMessage");
```

## Benennung
1. Wir verwenden [camelCase](https://de.wikipedia.org/wiki/Binnenmajuskel#Programmiersprachen) für protected und private fields und verwenden, wenn möglich readonly. Verwenden Sie auch [camelCase](https://de.wikipedia.org/wiki/Binnenmajuskel#Programmiersprachen) für Parameter.
2. Verwenden Sie keine Unterstrich-Präfix für Member-Variablen, z.B. _foo
3. Wir verwenden [PascalCasing](https://de.wikipedia.org/wiki/Binnenmajuskel#Programmiersprachen), um alle unsere public Variablen, Properties, Funktionen (einschließlich Konstruktor), Klassen, Interfaces, Structs und Enum-Typen (z.B. `Color.Red, Enum.Type`) zu benennen.
4. Interfaces beginnen immer mit einem großen „I“, daher IFoo
Schlüsselwörter
5. Wir geben immer die Sichtbarkeit an, auch wenn es die Voreinstellung ist (z.B. `private string foo` nicht `string foo`). Die Sichtbarkeit sollte der erste Modifikator sein (daher `public abstract` nicht `abstract public`).
6. Wir verwende das Schlüsselwort `this.` nur wenn notwendig.
7. Wir verwenden bei der Angabe des Datentyps niemals das Schlüsselwort `var`
8. Wir entfernen alle ungenutzten namespace imports (using)
9. Namespace Importe (usings) sollten am Anfang der Datei angegeben werden, außerhalb von Namensraumdeklarationen.
10. Einfache und Sinnvolle Bezeichnungen wählen  
11. **Alle Bezeichnungen und wenn möglich auch die Kommentare auf Englisch verfassen.**

## Dateiorganisation
1. Quelldateien sollten nur einen öffentlichen Typ enthalten, wobei bei Bedarf mehrere interne Typen erlaubt sind.
2. Quelldateien sollten den Namen des öffentlichen Typs in der Datei erhalten.
3. Verzeichnisnamen sollten nach dem verwendeten Namensraum für die darin enthalten Klasse benannt werden. 

```c#
//Pfad: .../MyNamespace/MyClass.cs

namespace MyNamespace 
{
    public class MyClass
    {
    }
}
```

4. Klassenmitglieder sollten logisch gruppiert und in **Regionen** gekapselt werden (**Felder, Konstruktoren, Eigenschaften, Ereignisse, Methoden, Private Interface-Implementierungen, verschachtelte Typen**).
Beispiel Datei
```c#
using System;

namespace MyNamespace 
{
    public class MyClass : IFoo 
    {
        #region Fields
        private int foo;
        #endregion

        #region Properties
        public int Foo 
	{ 
		get { … }
		set { … } 
	}
        #endregion

        #region Constructors
        public MyClass()
        {
           //...
        }
        #endregion

        #region Events
        public OnWhatEver(object sender, EventArgs e)  
        {   
            //...   
        }   
        #endregion

        #region Methods
        public void DoSomething()
        {
           //...  
        }

        public void FindSomething()
        {
           //...  
        }
        #endregion

        #region Private interface implementations
        private void IFoo.DoSomething()
        {
            DoSomething();
        }
        #endregion

        #region Nested types
        public class NestedType
        {
           //...  
        }
        #endregion
    }
}
```

## Code Dokumentation

Mindestens alle öffentlichen Funktionen sollten eine Dokumentation (summary) besitzen. Durch das eintippen von drei Slashs über einer Funktion wird in Visual Studio automatisch eine summray erstellt.
 
```c#
public class Foo   
{  
    /// <summary>Public stuff about the method</summary>  
    /// <param name=”bar”>What a neat parameter!</param>  
    public void MyMethod(int bar)  
    {  
       //...
    }  
}  
```

Wichtige Code-Fragmente können ggf. mit einen Kommentar versehen werden, dabei ist zu beachten, dass der Kommentar wenn möglich über der entsprechenden Zeile steht.
```c#
    //Create object to access Internet resources   
    WebClient myClient = new WebClient();   
        
    if(whatEver)
      SomeCode(); // Stuff about this singleline statement.
```