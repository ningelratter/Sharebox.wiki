Ich bitte dringend darum, **dass wir uns an Standards halten**, um es für alle einfacher und übersichtlicher zu halten - je mehr Standards desto leichter ist es fremden Code zu lesen. 
Das klingt alles furchtbar penibel - erleichtert uns aber immens die Arbeit.
***


1. _Kommentiert_ alles was ihr implementiert _SOFORT_. 

2. _Sortiert den Quelltext inhaltlich sinnvoll_ (bspw. für die GUI erst alle Buttons erzeugen, dann die Label, dann die  Textfields oder bei views mit vielen Elementen - der Reihenfolge entsprechned der Aufteilung in der GUI). Bei Serviceklassen entsprechend der Logik. 

3. Kommentierung der Klasse selbst mit Angabe des _Autors_ und der _Version(Datum)_!  
                    
                // 
		
                    /**
                    * 
                    * This GUI is the first view if a user want to register himself. Extends from
                    * ChangeablePanel.
                    * 
                    * @author MW
                    * @version 11.06.11
                    * 
                    * 
                    */

    Die Beschreibung der Klasse bitte immer über Autor und Version - sonst bekommen wir Schwierigkeiten bei       
    der Formatierung der Doku.

4. Inhaltlich zusammengehörende _Blöcke kommentieren_

	        //handling the event click exit
		exitButton.addActionListener(exitButtonClickedActionListener);
		setLayout(null);
		add(exitButton);
	
		// TextField name
		userName = new JTextField();
		userName.setBounds(213, 186, 248, 36);
		add(userName);
		userName.setColumns(10);

5. bitte _relevante Variablen_ in Konstruktoren und Methoden _nach vorn stellen_! Eine id ist wichtig und sollte niemals am Ende des Konstruktors stehen. 
  
            public User(String name, int id, double limit, String password, String mail, int language) {
		
                   setName(name);
		   setId(id);
		   setLimit(limit);
		   setPassword(password);
		   setMail(mail);
		   setLanguage(language);
	        }

6. _getter und setter Methoden_ der Objektklassen File, User, Directory brauchen nicht kommentiert werden!!!
   Diese erschließen sich von selbst. Komplexere getter Methoden eher.

7. In den Objektklassen _ alle setter und getter Methoden_ bitte entsprechend der Reihenfolge im Konstruktor anordnen.

8. _Variablen_ die zum Beginn einer Klasse implementiert werden sollten nach Relevanz und oder nach den _Datentypen_ angeordnet sein, das erleichtert die Suche.

9. Wenn ihr wisst, dass an einer Stelle inhaltlich noch nicht zu Ende implementiert wurde - dann kommentiert      bitte das ganze mit TODO. 
           
				if (user != null) {
					UserModel userModel = new UserModel(user);
					changePanel(new HomePanel(controller, userModel));
				} else {
					**// TODO exception: Falsches Passwort in der GUI**
				}

   Eclipse kann alle TODOs auch mit einer Funktion filtern, so dass wir eine Liste haben und sehen was noch zu tun ist.

10. Bevor ihr eine neue Version commited also hochladet dokumentiert bitte kurz Veränderungen etc. Was habt ihr neu implementiert, was ist noch zu tun!

11. Unter super wichtig ist, dass wir wissen wer gerade an was arbeitet - nicht dass Codeblöcke von zwei verschiedenen Personen bearbeitet werden und die Arbeit für einen von beiden umsonst war. 

12. Schreibt kleine Methoden und Klassen. Es gibt die eiserne Regel, dass eine Klasse nicht mehr als 100 Zeilen habe sollte. Beispielsweise habe ich jetzt das erzeugen einer id in eine eigene Methode ausgelagert. Das erleichtert einfach die Möglichkeit von Veränderung am Code, wenn sie nötig sind.
***

Ich möchte noch darauf hinweisen, dass ich die Packages umbenannt habe. Wir haben jetzt mehrere eins für die Models, Service und die Guis.

Die Controllerklasse ist nur zur Steuerung da. Inhaltlich macht sie nichts. Er erzeugt alle Services. Das checken und prüfen sind komplett Aufgaben der Serviceklassen.

Für jedes Panel(Gui) muss eine serialVersionUID angelegt werden, die braucht eclipse zur Identifizierung.

Die MainApplicationFrame.java im package gui ist unsere Start-Application.

Alle Services sind gezwungen die Superklasse des Controllers aufzurufen!!!

Wichtig für die Vererbung! Ein guter Leitfaden um zu überprüfen, ob Klassen von einander erben sind die Bezeichnungen von Klassen. Nur Serviceklassen können von einander erben genauso wie nur Modelklasse von einander erben. Kein Sinn macht das Erben, wenn der Userservice von einem UserModel erbt.