Ich bitte dringend darum, **dass wir uns an Standards halten**, um es für alle einfacher und übersichtlicher zu halten - je mehr Standards desto leichter ist es fremden Code zu lesen. 
Das klingt alles furchtbar penibel - erleichtert uns aber immens die Arbeit.
***


1. Kommentiert alles was ihr implementiert SOFORT. 
2. Sortiert den Quelltext inhaltlich sinnvoll (bspw. erst alle Buttons erzeugen, dann die Label, dann die     
   Textfields).
3. Kommentierung der Klasse selbst mit Angabe des Autors und der Version(Datum)!  
   /**
   * Diese GUI ist das Loginfenster.
   *@author MW
   *@version 11.06.11 
   *
   */ 
   Die Beschreibung der Klasse bitte immer über Autor und Version - sonst bekommen wir Schwierigkeiten bei       
   der Formatierung der Doku.

4. Inhaltlich zusammengehörende Blöcke kommentieren

	        //handling the event click exit
		exitButton.addActionListener(exitButtonClickedActionListener);
		setLayout(null);
		add(exitButton);
	
		// TextField name
		userName = new JTextField();
		userName.setBounds(213, 186, 248, 36);
		add(userName);
		userName.setColumns(10);

5. bitte relevante Variablen in Konstruktoren und Methoden nach vorn stellen! Eine id ist wichtig und sollte         
   niemals am Ende des Konstruktors stehen. 
  
       public User(String name, int id, double limit, String password, String mail, int language) {

		setName(name);
		setId(id);
		setLimit(limit);
		setPassword(password);
		setMail(mail);
		setLanguage(language);
	}

6. getter und setter Methoden der Objektklassen File, User, Directory brauchen nicht kommentiert werden!!!
   Diese erschließen sich von selbst. Komplexere getter Methoden eher.
7. In den Objektklassen bitte bei der Anordnung darauf achten, erst alle setter dann alle getter Methoden
   und diese bitte entsprechend der Reihenfolge im Konstruktor anordnen.
8. Variablen die zum Beginn einer Klasse implementiert werden sollten nach den Datentypen angeordnet sein -     
   das erleichtert die Suche.


