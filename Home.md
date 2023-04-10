## Funktionale Requirements:

##### Als User möchte ich durch Eingaben von Koordinaten die Größe des Restaurants ändern, die entstandenen Daten sollen gespeichert und auf ausgegeben werden.

REQ1: Funktion = Eingabe von Koordinaten | Verhalten = Das System soll dem User erlauben, durch Eingabe von Koordinaten die Größe des Restaurants zu ändern und die folgenden Daten zu speichern  und auszugeben.

 

##### Als User möchte ich Tische mit den bezüglichen Parametern hinzufügen und entfernen, die entstandenen Daten sollen gespeichert und ausgegeben werden.

REQ2: Funktion = Hinzufügen und entfernen von Tischen | Verhalten = Das System soll dem User ermöglichen, Tische durch Angabe von Parametern hinzuzufügen und zu entfernen.

 

##### Als User möchte ich die Möglichkeit haben, eine Tisch mit dem Parameter Zeit und Kontaktperson zu buchen, damit Tische belegt sind und Contact-Tracing möglich ist.

REQ3: Funktion = Tische buchen | Verhalten = Das System erlaubt dem User durch Angabe von Zeit und Name einen Tische zu buchen.

 

##### Als User möchte ich die Möglichkeit haben, einzelne Daten einer Kontaktperson oder den Stand einer Reservierung zu ändern.

REQ4: Funktion = Daten ändern/aktualisieren | Verhalten = Das System soll dem User ermöglichen, durch Änderung von einzelnen Parametern, Daten einer Kontaktperson oder den Reservierungsstatus zu ändern/aktualisieren.

 

## Nicht-Funktionale Requirements

NONREQ1: Das System soll in der Lage sein, nach einem Systemausfall die wichtigsten Daten wiederherzustellen.

NONREQ2: Die App soll mehrere Nutzer gleichzeitig unterstützen, ohne an Leistung zu verlieren

NONREQ3: Das System muss vor unbefugtem Zugriff gesichert sein

NONREQ4: Die App muss einfach zu bedienen und zu verstehen sein

 

## Constraints:

1.      Nur positive integer bei Eingabe von Zahlen wie Datum, Anzahl an Personen, Anzahl an Tischen

2.      Beschränkung bei der Angabe vom Datum (bei einer Reservierung darf das Datum nicht in der Vergangenheit sein)

3.      Bei der Anlegung eines Tisches(mit Angabe von Zeit), darf der Tisch nicht schon besetzt sein(zur spezifischen Zeit)

## USER STORIES + ACC. CRITERIA

#### 1. Als User möchte ich über eine Benutzeroberfläche die Möglichkeit haben, die Größe des Restaurants mit Koordinaten zu ändern (neu anlegen wäre ändern von 0/0 auf x/y), damit ein Grundriss des Restaurants entsteht, die entstandenen Daten sollen gespeichert und auf der Benutzeroberfläche ausgegeben werden.

 

               Given:   Ein User ändert die Größe des Restaurants
               When:   Die Parameter positive Integer sind

               Then:     Die neuen Koordinaten werden eingelesen gespeichert und ausgegeben

 

 

               Given:   Ein User ändert die Größe des Restaurants
               When:   Die Parameter sind keine positive Integer

               Then:     Eine entsprechende Error-Meldung wird ausgegeben

 

               Given:   Ein User ändert die Größe des Restaurants
When:   Die Parameter positive Integer sind aber im Programm ist ein Problem beim Speichern

               Then:     Eine entsprechende Error-Meldung wird ausgegeben.

 

 

#### 2.Als User möchte ich über eine Benutzeroberfläche die Möglichkeit haben, Tische mit den Parametern <Größe> und <Koordinaten> hinzuzufügen und zu entfernen, damit ein Plan des Restaurants entsteht, die entstandenen Daten sollen gespeichert und auf der Benutzeroberfläche ausgegeben werden.

 

Acceptance Criteria:

               Given:   Ein Benutzer legt einen neuen Tisch an

               When:   Die Koordinaten sind im Grundriss enthalten

               Then:     Ein Tisch ist im Grundriss eingetragen

Given:   Ein Benutzer legt einen Tisch an

               When:   Die Koordinaten sind belegt

Then: Ein Tisch wird nicht im Grundriss eingetragen und eine entsprechende Error-Meldung wird ausgegeben

 

               Given:   Ein Benutzer legt einen Tisch an

               When:   Die Koordinaten sind keine positiven Integer

               Then:     Eine entsprechende Error-Meldung wird ausgegeben

 

#### 4. Als User möchte ich über eine Benutzeroberfläche die Möglichkeit haben einen Tisch mit dem Parameter Zeit und Kontaktperson (Name und Telefonnummer) zu buchen, damit Tische belegt sind und Contact-Tracing möglich ist. Die entstandenen Daten sollen gespeichert und auf der Benutzeroberfläche ausgegeben werden. Optional lässt sich ein Zeitraum bei der Reservierung angeben, Default ist 1 Stunde.

 

               Given:   Ein User bucht einen Tisch

               When: Ein existierender Tisch wird über Tischnummer oder Koordinaten angesprochen und der Parameter <Zeit> ist im Format yyyy:mm:dd:hh:mm und der Parameter <Name> ist nicht länger als 30 Zeichen und die Telefonnummer besteht aus nicht mehr als 20 positiven Integer.

               Then:     Ein Tisch wird für diesen Zeitraum als gebucht gespeichert und ausgegeben.

 

               Given:   Ein User bucht einen Tisch

               When:   Der angesprochene Tisch existiert nicht

               Then:     Eine entsprechende Error-Meldung wird ausgegeben

 

 

               Given:   Ein User bucht einen Tisch

               When:   Beim Parameter Zeit ist yyyy > 2020, mm < 13, dd < 32, hh < 24 oder mm < 60

               Then:     Eine entsprechende Error-Meldung wird ausgegeben

 

               Given:   Ein User bucht einen Tisch

               When: Der Name der Kontaktperson beinhaltet Nummern oder ist zu lange

               Then:     Eine entsprechende Error-Meldung wird ausgegeben

              

               Given:   Ein User bucht einen Tisch

               When: Die Telefonnummer der Kontaktperson besteht nicht aus positiven Integer oder ist zu lange.

               Then:     Eine entsprechende Error-Meldung wird ausgegeben

 

               Given:   Ein User bucht einen Tisch

               When:   Der Tisch ist bereits im Zeitraum belegt (+- zu definierende)

               Then:     Eine entsprechende Error-Meldung wird ausgegeben

 

#### 5. Als User möchte ich über eine Benutzeroberfläche die Möglichkeit haben, einzelne Parameter der Kontaktpersonen oder aktuellen Reservierungen zu ändern, damit bei Änderungen der Reservierungen diese erfasst werden können, die entstandenen Daten sollen gespeichert und auf der Benutzeroberfläche ausgegeben werden.




               Given: Ein User ändert die Kontaktperson

               When:   Die Kontaktperson existiert

               Then:     Die neuen Daten werden gespeichert und ausgegeben

 

               Given:   Ein User ändert die Kontaktperson

               When:   Die Kontaktperson existiert nicht

               Then:     Eine entsprechende Error-Meldung wird ausgegeben

 

#### 6. Als User möchte ich über eine Benutzeroberfläche die Möglichkeit haben die Daten der rundherum belegten Tische auszugeben unter Angabe eines Tisches eines Abstandes, und eines Zeitraums (von yyyy:mm:dd:hh:mm bis yyyy:mm:dd:hh:mm), damit ein Kontakt-Tracing durchgeführt wird.

 

 

               Given:   Ein User startet das Kontakt-Tracing

              When:  Der angegeben Tisch existiert, der Abstand ist kleiner als die größte Koordinate, der  Startzeitraum liegt vor dem Ende-Zeitraum und die Parameter Zeit sind im richtigen Format. Das Datum des Ende-Zeitraums ist kleiner als der aktuelle Zeitpunkt.

             Then:  Alle Tische, die in diesen Abstand fallen und im Zeitraum belegt waren, werden ausgegeben, alle Kontaktpersonen der belegten Tische werden im Zeitraum ausgegeben. Diese Daten werden gespeichert.


