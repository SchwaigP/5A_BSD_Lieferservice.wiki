![Project Setup](https://drive.google.com/file/d/0B7DzKX1TubxFcDcwZmtHLW52RXM/view?usp=sharing)Welcome to the 5A_BSD_Lieferservice wiki!

# Java
Mit Java soll die Android Applikation erstellt werden. Mit dieser wird es später möglich sein, sich Gerichte und ganze Menüs nach belieben zusammenstellen zu können. Es existieren auch vorgefertigte Menüs und Gerichte die dann nur noch bestellt werden müssen.

## User
Ein User kann Ware bestellen.(Ob Registrierung notwendig oder nicht muss noch evaluiert werden)
Er gibt dazu eine gewünschte Lieferadresse ein und einen Namen, auf denjenigen die Bestellung dann lautet.
Die Bezahlung erfolgt nur vor Ort in bar.

# Datenbank
Diese hat die Aufgabe, alle eingehenden Bestellungen zu verwalten, sowie alle Zutaten und fertigen Gerichte und Menüs zu speichern.
## Beispiel
              ### DB-Table: Ingredients
                  1   Rindfleisch    1,50€
                  2   Wokgemüse      2,60€
                  ...
 
              ### DB-Table: Delivery
                  M1  Rindfleisch    1,50€   Musterstraße 6    Herr Mustermann
                  M1  Wokgemüse      2,60€   Musterstraße 6    Herr Mustermann
                  M2  Wokgemüse      2,60€   Musterweg 57      Frau Musterfrau

# C-Sharp
Mit C-Sharp soll eine Desktopanwendung realisiert werden, die dem Administrator die Möglichkeit bietet, neue Gerichte, Menüs oder Zutaten einzufügen, etc.