# Exercise 1: Read interactive reports

# Szenario

Congratulations! As of today, you are a data analyst for Microsoft's Skateboard Store.

It is important to understand what data is included. The dataset contains information about the sales of skateboards in different stores.

The data includes, among other things, details such as:

- the date of sale
- the price
- Discount promotions
- Return rate
- the name of the store where the sale was made.

You can use this information to identify trends in sales and make decisions about how the skateboard store should conduct its business.

# Anleitung

- Wie öffne ich die Datei für diese Übung in Power BI Service?
    
    Um einen Arbeitsbereich namens "Power BI Service Schulung" in Power BI Service zu öffnen, folge diesen Schritten:
    
    1. Gehe zur Power BI-Website: [https://app.powerbi.com/](https://app.powerbi.com/).
    2. Melde dich mit deinem Microsoft-Konto an.
    3. Klicke auf "Arbeitsbereiche" in der linken Navigationsleiste.
    4. Klicke auf "Power BI Service Schulung"
    5. Klicke auf “Übung 1”

## Aufgabe 1

Erkunde dich im Bericht und entwickle ein Grundverständnis für die Daten, nutze dafür beide Seiten des Berichtes.

- Wie wechsle ich zwischen Seiten eines Berichtes?
    
    ![Untitled](Untitled%2033.png)
    
    Nutze dafür die linken Seitenbereich mit der Überschrift “Seiten”
    

## Aufgabe 2

Der Marketingmanager der Microsoft Skateboard Stores möchte eine Werbekampagne starten und braucht deine Hilfe!

<aside>
💡 Für die folgenden Aufgaben gibt es oft mehr als eine korrekte Antwort. Diskutiert eure Lösungsansätze mit euren Sitznachbarn.

</aside>

1. Er fragt sich, welches Produkt derzeit am wenigsten Umsatz erwirtschaftet, um durch eine Rabattaktion die Verkaufszahlen zu erhöhen. Welches Produkt sollte er wählen?
    - 💡 Tipp
        
        Produkte sind im Skateboard Store in Kategorien und Segmente unterteilt
        
2. Um die Kampagne zu optimieren, empfiehlt es sich das Alter der Zielgruppe zu definieren. Welche Altersgruppe würdest du dem Marketingmanager empfehlen um die Kampagne so erfolgreich wie möglich zu machen?
    - 💡 Tipp
        
        Nutze den Analysebaum auf der Seite *Umsatz*
        
3. Es gibt die Möglichkeit die Werbung vermehrt einem bestimmten Geschlecht zu zeigen. Wie wirkt sich das Geschlecht der Kunden auf den durchschnittlichen Umsatz aus?
    - 💡 Tipp
        
        Nutze die Einflussfaktoranalyse auf der Seite *Umsatz*
        
4. Der Marketingmanager überlegt in die Werbekampagne eine Bundle-Aktion zu integrieren. Welches Board kauften Kunden am meisten zusammen mit dem in Aufgabe 2. Punkt 1. gewählten Produkt?
    
    (Falls du Aufgabe 2. Punkt 1. noch nicht geschafft hast, gehe davon aus, dass *Flow* das Produkt ist)
    
    - 💡 Tipp
        
        Nutze die Warenkorbanalyse als Drillthrough auf dem gewählten Produkt auf der Umsatz Seite:
        
        ![Untitled](Untitled%2034.png)
        

## Aufgabe 3

Der Salesmanager der Microsoft Skateboard Stores braucht ein paar Zahlen für sein nächstes Meeting mit dem Geschäftsführer.

1. Wie viel kostet ein Skateboard mit dem PowerPoint Design? (”Unit price”)
    - 💡 Tipp
        
        Finde das PowerPoint Produkt auf der Umsatzseite. Wenn du den Mauszeiger darüber bewegst, öffnet sich ein Tooltip. Alternativ kannst du das Q&A Tool auf Englisch fragen: “What is the unit price of PowerPoint?”
        
2. Welcher Shop hat die meisten Verluste durch Retouren von SharePoint Skateboards verbucht? Wie hoch waren die Retouren?
    - 💡 Tipp
        
        Wähle erst Sharepoint Skateboards auf der Retouren Seite aus. Danach sind die Retouren pro Shop bereits nach Produkt gefiltert.
        
3. Er braucht ein Kreisdiagramm das die Anzahl der Retouren pro Altersgruppe zeigt. Generiere es mit dem Q&A Tool auf der Retouren Seite.
    - 💡 Tipp
        
        Q&A ist nur auf Englisch verfügbar. Gib deshalb den folgenden Text in das Tool ein:
        
        ```flow
        pie chart of units returned by age
        ```