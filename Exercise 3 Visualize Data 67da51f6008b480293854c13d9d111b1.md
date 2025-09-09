# Exercise 3: Visualize Data

<aside>
💡 Es gibt für diese Übung keine Datei im Arbeitsbereich, da es deine Aufgabe ist, die Datei zu erstellen.

</aside>

# Briefing: Datensatz

Du arbeitest beim Skateboard Store von Microsoft und möchtest die IT Ausgaben aus dem Kalenderjahr 2022 auswerten. Die Ausgaben wurden nach den folgenden Kategorien gruppiert:

1. Datum (an welchem Tag die Kosten entstanden sind)
2. IT Bereich & Unterbereich
3. Unternehmensbereich

Die Ausgaben sind pro Monat aggregiert.

Die Daten sind auf einem Azure SQL-Server gespeichert.

- Kennst du dich mit SQL aus? Klicke hier!
    
    Schaue dir die Daten direkt auf dem Server vor dieser Übung an und versuch das Datenmodell zu verstehen.
    
    Die Zugangsdaten sind wie folgt:
    
    Server: vexbisqlserver.database.windows.net
    Datenbank: PowerBIforConsultants
    User: ventum
    Passwort: BIrocks4ever
    
    Du brauchst eine Software die auf Azure-SQL Datenbanken zugreifen kann, wie bspw. Excel PowerQuery oder TablePlus. Falls du keine installiert hast, wähle den zweiten Reiter aus.
    
- Wenn nicht, klicke hier!
    
    Hier ist eine Excel Version der Daten die Power BI von einem SQL Server abruft:
    
    [Übung 1 Ersatz.xlsx](bung_1_Ersatz.xlsx)
    
    Öffne sie und versuche die Daten zu verstehen bevor du mit der Übung fortfährst.
    

# Teil 1: Daten visualisieren

*Bitte gehe erst zurück zu den **Bonusaufgaben** wenn du Teil 1 und 2 geschafft hast!*

**Erstellung eines neuen Berichtes**

1. Navigiere in den [Arbeitsbereich](Arbeitsbereich%209bb8350a31ef4ab9b4ff892f3dbd74fd.md) dieser Schulung
2. Füge einen neuen Bericht hinzu
3. Wähle “Veröffentlichtes Datenset”
4. Klicke auf das Datenset “IT-Kosten”
5. Klicke auf “Leeren Bericht erstellen”
    
    <aside>
    ⚠️
    
    Wichtig:
    
    ![Untitled](Untitled%206.png)
    
    Falls du dich verklickt hast: Gehe zurück auf Home und wiederhole von Schritt 1. Bei der Aufforderung zum Speichern klicke auf “Nicht Speichern”.
    
    </aside>
    

**Visualisierungen erstellen**

1. [Liniendiagram](Liniendiagram%206f98e464c5114bb3a6634175132bd686.md) der IT-Kosten pro Monat
    - 💡 Tipp
        
        ‘Transaktionen‘[Datum] als X-Axe + ‘Transaktionen‘[Kosten] als Y-Axe
        
    - 📝 Schritt-für-Schritt Erklärung
        1. Füge ein [Liniendiagram](Liniendiagram%206f98e464c5114bb3a6634175132bd686.md) hinzu
            - *Wo kann ich Visualisierungen hinzufügen?*
                
                ![Untitled](Untitled%207.png)
                
        2. Füge aus dem Datenbereich ‘Transaktionen‘[Datum] als X-Axe + ‘Transaktionen‘[Kosten] als Y-Axe ein
            - *Wie kann ich Daten zu einer Visualisierung hinzufügen?*
                
                Ziehe die gewünschten Daten aus dem Datenbereich in den Visualisierungsbereich
                
        3. Im Dropdown Menu des zuvor im Visualisierungspanel als X-Axe eingefügten Datum: ändere “Datumshierarchie” zu “Datum” 
            
            ![Untitled](Untitled%208.png)
            
    - 🔑 Fertige Visualisierung anzeigen
        
        *Überprüfe ob deine Werte die selben sind:*
        
        ![Untitled](Untitled%209.png)
        
        **Bonusaufgabe:** Formatiere die Visualisierung so wie im Lösungsvorschlag
        
        - Wie formatiere ich Visualisierungen?
            
            Du findest viele Einstellungen unter dem Reiter “Visual formatieren” auf der rechten Seite deines Bildschirms.
            
            ![Untitled](Untitled%2010.png)
            
        
    
1. [Karte](Karte%20563be9666b174ce294438d04b65a3ad2.md)  mit der Anzahl der verschiedenen IT-Unterbereiche
    - 💡 Tipp
        
        Wähle [IT-Unterbereich ID] als Feld aus der ‘IT-Bereich‘ Tabelle als Wert. Ändere die Aggregierung über das Dropdown Menü des Wertes zu “Anzahl(Eindeutig)”.
        
    - 📝 Schritt-für-Schritt Erklärung
        1. Füge ein [Karte](Karte%20563be9666b174ce294438d04b65a3ad2.md) -Visual hinzu auf dem die Gesamtanzahl aller IT-Unterbereiche angezeigt wird (egal ob diese in diesem Jahr Ausgaben hatten oder nicht).
        2. Wähle dafür [IT-Unterbereich ID] als Feld aus der ‘IT-Bereich‘ Tabelle als Wert. Ändere die Aggregierung über das Dropdown Menü des Wertes zu “Anzahl(Eindeutig)”.
            
            ![Untitled](Untitled%2011.png)
            
    - 🔑 Fertige Visualisierung anzeigen
        
        *Überprüfe ob deine Werte die selben sind:*
        
        ![Untitled](Untitled%2012.png)
        
        **Bonusaufgabe:** Formatiere die Visualisierung so wie im Lösungsvorschlag
        
        - Wie formatiere ich Visualisierungen?
        

1.  [Karte](Karte%20563be9666b174ce294438d04b65a3ad2.md)  mit der Anzahl der einzelnen IT-Unterbereiche mit Ausgaben im Dezember 2022 
    - 💡 Tipp
        
        Wähle [**IT-Unterbereich ID**] als Feld aus der **‘Transaktionen‘ Tabelle** als Wert und setze einen Filter für den Monat. Wir nutzen den Wert aus der Transaktionen Tabelle weil wir nur so nach den Werten aus dieser Tabelle filtern können.
        
    - 📝 Schritt-für-Schritt Erklärung
        1. Füge ein weiteres Karten-Visual hinzu auf dem die Gesamtanzahl aller IT-Bereich angezeigt werden, die im Dezember 2022 Kosten hatten. D.h. wir wollen alle IT-Unterbereich aufzählen, für die wir in dieser Zeit aktive Projekte hatten bei denen Kosten angefallen sind.
        2. Wähle [IT-Unterbereich ID] als Feld aus der ‘Transaktion‘ Tabelle als Wert. Ändere die Aggregierung über das Dropdown Menü des Wertes zu “Anzahl(Eindeutig)”. Dafür musst du das Monatsfeld (Teil der Date Hierarchy) in die „Filter für dieses Visual“ Spalte ziehen und den Monat Dezember auswählen.
            
            ![Untitled](Untitled%2013.png)
            
    - 🔑 Fertige Visualisierung anzeigen
        
        *Überprüfe ob deine Werte die selben sind:*
        
        ![Untitled](Untitled%2014.png)
        
        **Bonusaufgabe:** Formatiere die Visualisierung so wie im Lösungsvorschlag
        
        - Wie formatiere ich Visualisierungen?

1. [Tabelle](Tabelle%205b64b77634bb4cb7ad35cf577e2c75b5.md) mit Auflistung aller Unternehmensbereiche
    - 📝 Schritt-für-Schritt Erklärung
        1. Füge eine [Tabelle](Tabelle%205b64b77634bb4cb7ad35cf577e2c75b5.md)  hinzu die alle Unternehmensbereiche aufführt
        2. Wähle “Unternehmensbereich” von der Tabelle “Unternehmensbereich” aus.
    - 🔑 Fertige Visualisierung anzeigen
        
        *Überprüfe ob deine Werte die selben sind:*
        
        ![Untitled](Untitled%2015.png)
        
        **Bonusaufgabe:** Formatiere die Visualisierung so wie im Lösungsvorschlag
        
        - Wie formatiere ich Visualisierungen?
        
    
    <aside>
    🧪 Klicke auf die Einträge in der Branchentabelle und beobachte, wie sich die anderen Visualisierungen verändern!
    
    </aside>
    
2. [Gestapeltes Säulendiagram](Gestapeltes%20S%C3%A4ulendiagram%2096c21cee498c4986b08e95371fbc36fb.md) (100%) als prozentuale Übersicht der Unternehmensbereichskosten pro Monat
    - 💡 Tipp
        
        Kopiere das Liniendiagramm und ändere den Visual-Typ zu „Gestapeltes Säulendiagram **(100%)**“
        
    - 📝 Schritt-für-Schritt Erklärung
        1. Kopiere das Liniendiagramm (Strg+C, dann Strg.+V)
        2. Ändere den Visual-Typ zu „Gestapeltes Säulendiagram (100%)“, indem du unter Visualisierungen auf [Gestapeltes Säulendiagram](Gestapeltes%20S%C3%A4ulendiagram%2096c21cee498c4986b08e95371fbc36fb.md) (100%)  drückst.
        3. Füge im kopierten Diagramm [Unternehmensbereich] als Legende hinzu.
            
            ![Untitled](Untitled%2016.png)
            
        
    - 🔑 Fertige Visualisierung anzeigen
        
        *Überprüfe ob deine Werte die selben sind:*
        
        ![Untitled](Untitled%2017.png)
        
        **Bonusaufgabe:** Formatiere die Visualisierung so wie im Lösungsvorschlag
        
        - Wie formatiere ich Visualisierungen?
        
    
    <aside>
    🧪 Halte die ”Strg”-Taste gedrückt und wähle verschiedene Branchen in der Tabelle Branche aus. Beobachte, wie die Gesamtausgaben je nach Auswahl variieren.
    
    </aside>
    
3. [Matrix](Matrix%20b83bd841533c47b4875a659760045e23.md)  mit Kosten nach Monat und IT-Bereich
    - 📝 Schritt-für-Schritt Erklärung
        1. Füge ein [Matrix](Matrix%20b83bd841533c47b4875a659760045e23.md) Visual hinzu
        2. Wähle unter Datum > Date Hierarchy [Monat] als Zeilenfeld aus, ‘IT-Bereich’[IT-Bereich] als Spaltenfeld und ‘Transaktionen’[Kosten] als Wertfeld.
            
            ![Untitled](Untitled%2018.png)
            
    - 🔑 Fertige Visualisierung anzeigen
        
        *Überprüfe ob deine Werte die selben sind:*
        
        ![Untitled](Untitled%2019.png)
        
        **Bonusaufgabe:** Formatiere die Visualisierung so wie im Lösungsvorschlag
        
        - Wie formatiere ich Visualisierungen?
        
    
    <aside>
    🧪 Klick in die Matrix und beobachte, wie sich die KPIs verändern, je nachdem, welche Zelle ausgewählt ist. Macht es einen Unterschied, ob man auf einen Zeilentitel, einen Spaltentitel oder auf einen der numerischen Werte in der Tabelle klickt? Wenn ja, warum?
    
    </aside>
    
    <aside>
    🧪 Denkaufgabe: Was wäre wenn wir Daten von mehr als einem Jahr hätten? Wie würde sich unsere Matrix verändern?
    
    </aside>
    

- **🔑 Endergebnis anzeigen**
    
    *Überprüfe ob deine Werte die selben sind:*
    
    ![Untitled](Untitled%2020.png)
    
    (Natürlich ist dies nur ein Lösungsbeispiel und nicht ein perfekter Bericht)
    

**Bonusaufgabe:** Füge ein [Datenschnitt](Datenschnitt%204d1f862a25c4493baca65808ff55c830.md)  Visual mit den IT-Bereichen als Wert ein. Ändern Sie die Ausrichtung, die Hintergrundfarbe und die Schriftfarbe, sodass es wie auf dem Screenshot aussieht:

![Untitled](Untitled%2021.png)

**Bonusaufgabe:** Formatiere den Bericht so, dass er einen Titel hat, den Farben von Traton entspricht und das Logo von Traton zeigt.

<aside>
⚠️ Vergiss nicht deinen Bericht zu speichern. Bitte füge deinen Vornamen in den Berichtnamen ein um Verwechslungen vorzubeugen.

</aside>

# Teil 2: Ziele als Metriken festlegen

Dein Vorgesetzter hat dir die Aufgabe gegeben, die monatlichen IT Kosten auf einen Wert von unter 50 Millionen Euro zu verringern. Du hast dafür bis zum 01.01.2024 Zeit. Erstelle eine Scorecard (Metriken) um die Fortschritte zum Ziel transparent mit deinem Vorgesetzten zu teilen. 

**Erstellung einer neuen Scorecard (Metriken)**

1. Navigiere in den [Arbeitsbereich](Arbeitsbereich%209bb8350a31ef4ab9b4ff892f3dbd74fd.md) dieser Schulung
2. Füge eine neue Scorecard hinzu
    - 💡 Tipp
        
        ![Untitled](Untitled%2022.png)
        
3. Füge einen Titel hinzu
4. Wähle für aktuellen Wert die letzten monatlichen Gesamtkosten aus dem zuvor erstellten Bericht aus
    - 📝 Schritt-für-Schritt Erklärung
        1. Klicke auf “Einrichten”
            
            ![Untitled](Untitled%2023.png)
            
        2. Wähle “Mit Daten verbinden”
        3. Klicke auf den Bericht den du zuvor erstelltest hast
        4. Wähle das Liniendiagram IT-Kosten pro Monat aus
        
        ![Untitled](Untitled%2024.png)
        
        *Danach sollte das Feld so aussehen:*
        
        ![Untitled](Untitled%2025.png)
        
5. Füge manuell ein Ziel hinzu (bspw. 50 Millionen €)
    - 📝 Schritt-für-Schritt Erklärung
        
        Den Wert manuell eingeben:
        
        ![Untitled](Untitled%2026.png)
        
6. Füge ein Fälligkeitsdatum hinzu (bspw. 1 Jan 2024 €)
- **🔑 Ergebnis anzeigen**
    
    *Überprüfe ob deine Werte die selben sind:*
    
    ![Untitled](Untitled%2027.png)
    
- ❓ Warum sehe ich keine Trendlinie?
    
    ***Einfache Erklärung: Limitierung von Power BI***
    
    *Erweiterte Erklärung:*
    
    Nur wenn der Wert bei einer historisierten Visualisierung (d.h. einer Visualisierung die das Datumsfeld nutzt) ausgewählt wird, kann ein Trend erkannt werden.
    
    **Beispiel 1:**
    
    ![Untitled](Untitled%2024.png)
    
    Hier ist in diesem Liniendiagramm das Datumsfeld ausgewählt. Es wird eine Trendlinie angezeigt.
    
    **Beispiel 2:**
    
    ![Untitled](Untitled%2028.png)
    
    Hier sind zwar die Monate erwähnt, jedoch nicht das original Datumsfeld. Deshalb gibt es keine Trendlinie.
    

**Scorecard abonnieren**

Du möchtest wöchentlich an dein Ziel erinnert werden. Richte dir dafür ein Email-Abo ein.

1. Klicke auf “Scorecard abonnieren”

![Untitled](Untitled%2029.png)

1. Wähle die Frequenz und klicke auf “Speichern”

- **🔑 Ergebnis anzeigen**
    
    *Überprüfe ob deine Werte die selben sind:*
    
    ![Untitled](Untitled%2030.png)