Ich bitte dringend darum, **dass wir uns an Standards halten**, um es für alle einfacher und übersichtlicher zu halten - je mehr Standards desto leichter ist es fremden Code zu lesen. 
Das klingt alles furchtbar penibel - erleichtert uns aber immens die Arbeit.
***


1. _Kommentiert_ alles was ihr implementiert _SOFORT_. 

2. _Sortiert den Quelltext inhaltlich sinnvoll_ (bspw. erst alle Buttons erzeugen, dann die Label, dann die  Textfields).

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

7. In den Objektklassen bitte bei der Anordnung darauf achten,_ erst alle setter dann alle getter Methoden_
   und diese bitte entsprechend der Reihenfolge im Konstruktor anordnen.

8. _Variablen_ die zum Beginn einer Klasse implementiert werden sollten nach den _Datentypen_ angeordnet    
   sein das erleichtert die Suche.

9. Wenn ihr wisst, dass an einer Stelle inhaltlich noch nicht zu Ende implementiert wurde - dann kommentiert      bitte das ganze mit TODO. 
           
				if (user != null) {
					UserModel userModel = new UserModel(user);
					changePanel(new HomePanel(controller, userModel));
				} else {
					**// TODO exception: Falsches Passwort in der GUI**
				}

10. Bevor ihr eine neue Version commited also hochladet dokumentiert bitte kurz Veränderungen etc. Was habt ihr neu implementiert, was ist noch zu tun!

11. Unter super wichtig ist, dass wir wissen wer gerade an was arbeitet - nicht dass Codeblöcke von zwei verschiedenen Personen bearbeitet werden und die Arbeit für einen von beiden umsonst war. 

