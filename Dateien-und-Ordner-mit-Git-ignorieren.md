Bestimmte Dateien, wie z.B. eclipse-Metadaten (_.classpath_, _.project_) oder kompilierte Klassen (_bin_) gehören nicht ins Repository, da sie keine 'echten' Änderungen bedeuten. Diese Dateien sollten demnach nicht mit _git add_ unter Versionskontrolle gestellt werden, sondern 'untracked' bleiben.

Damit git nicht jedes Mal nervt, dass es unbeobachtete Dateien gibt, kann man diese zu einer List von **ignorierten Dateien** hinzufügen. Erzeugt einfach im Hauptverzeichnis des Projekts eine Datei _.gitignore_
und schreibt dort alle Datei- oder Ordnernamen rein, die ihr nicht mit hochladen wollt. Oder ihr zieht eucht mit _git pull_ einfach die eingecheckte _.gitignore_-Datei.

[Hier](http://de.gitready.com/beginner/2009/01/19/ignoring-files.html) ist eine beispielhafte Erklärung von .gitignore-Dateien.
