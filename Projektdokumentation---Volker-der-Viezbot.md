# 1. Projektvorstellung

Ziel des Projekts war es, einen Quizbot in Form einer Web-App zu programmieren. Der Quizbot sollte dabei Fragen rund um das Thema Viez stellen, da er im Rahmen eines Projekts der Digital Humanities in eine Website zum Thema [“Viez als regionales Kulturgut”](https://digitalviez.github.io/) eingebunden werden sollte. Zur Umsetzung des Projekts gehörten somit die Recherche über das Erstellen einer Web-App mit Ruby on Rails (RoR), das anschließende Hosten und eine Quiz-Architektur, die dem User suggerieren soll, er befinde sich in einem Chat mit einem Viez-Experten. 

# 2. Grundlagen

Im Folgenden soll kurz auf die Grundlagen zu unserem Viezbot eingegangen werden. Dazu stellt RoR das Grundgerüst der Web-App. RoR ist ein open source framework für die Webentwicklung, das sehr dynamisch nutzbar ist. Es wurde mit Ruby entwickelt, einer objektorientierten Programmiersprache ähnlich wie Python und Pearl, erlaubt aber auch die Nutzung anderer Programmiersprachen, die für die Webentwicklung gängige Standards darstellen. Für das Layout und das Grundgerüst des Chatablaufs wurde der Java Script (JS) Code der [chat-bubble](https://github.com/dmitrizzle/chat-bubble) implementiert und anschließend für unsere Zwecke modifiziert. 
Um die Web-App zu hosten, wurde die Cloud-Plattform [Heroku](https://www.heroku.com/home) verwendet, da sie mit Ruby Programmen kompatibel ist und kostenlos für eine gewisse Zeit an Stunden im Monat nutzbar ist. Damit der Code auch auf Heroku online gehen kann, muss allerdings ein verknüpftes Github Repository angelegt sein. So wird der Code automatisch in der Cloud aktualisiert.

# 3. Methodik und Installation

## 3.1. Ruby on Rails Setup

Die Installation und Inbetriebnahme von RoR ist bereits sehr detailliert auf der eigenen [Homepage von RoR](https://guides.rubyonrails.org/v5.0/getting_started.html) beschrieben. Deshalb wird an dieser Stelle lediglich darüber hinaus vorgestellt, wie RoR auf dem Mac installiert werden kann. Am einfachsten und effektivsten geht die Installation mit dem Paketmanager [Homebrew](https://brew.sh). Mit *brew install* können alle nötigen Abhängigkeit installiert werden, um anschließend genau wie bei Windows auch mit *gem install rails* RoR zu installieren.

## 3.2. Datenbank

Da unser Chatbot das Quiz dynamisch erzeugen und dabei bei jedem Quiz-Durchlauf aus einem Pool von 20 Fragen jeweils 10 zufällig auswählen sollte, bot es sich an, alle Fragen, Antworten und Funfacts in einer Datenbank abzulegen.
Zur Erstellung des Datenbankschemas wurde die relationale Datenbank [PostgreSQL](https://www.postgresql.org/) wegen ihrer Kompatibilität mit Heroku einerseits und ihrer einfachen Handhabung, sowie Mächtigkeit und schnellen Performance andererseits gewählt. 
Vor der Erzeugung der Datenbank wurde zunächst ein ER-Diagramm entworfen, welches die jeweiligen Tabellen und ihre Attribute, sowie Schlüssel und Fremdschlüssel abbildet. Besonders wichtig war dabei die Verknüpfung zwischen der Question- und der Answer-Tabelle, welche in Abbildung 1 zu sehen ist.
 
![Viezbot ER Diagram(1)](https://user-images.githubusercontent.com/76204423/155406858-71cb2b32-a26d-44a3-942f-3b981ddd7c43.png)
<p align = "center">Abbildung 1: Relation der Question- und der Answer-Tabelle als ER-Diagramm.</p>

Durch den Fremdschlüssel *question_id* in der Answer-Tabelle, der auf den Primärschlüssel der Question-Tabelle verweist, kann in Ruby on Rails mittels *.answer* direkt auf die zugehörigen Antworten auf jede Frage zugegriffen werden. Alle Daten sind zudem unter *db\seeds.rb* abgelegt und können so jederzeit eingesehen, aktualisiert und erweitert werden.

## 3.4 Anpassungen

Da es sich bei chat-bubble um eine Javascript-Anwendung handelt, war es mit leichten Anpassungen problemlos möglich den Code in unserer RoR-Anwendung nachzunutzen. Dazu mussten lediglich die CSS-, Java-Script und HTML-Dateien in den entsprechenden Ordnern abgelegt und ein veralteter Code-Block aktualisiert werden. Zusätzlich musste der Code um die Funktionen *count_right_answers* und *evaluate_quiz* zur Quiz-Auswertung erweitert und die Funktionen *this.answer* und *this.reply*, welche der Dialogsteuerung dienen, so angepasst werden, dass ein Wechsel zwischen Quiz und normalem Chat problemlos möglich ist. In der als JSON-Objekt abgelegten Dialogstruktur wurde zudem der Eintrag *correct* hinzugefügt, welcher speichert, ob eine korrekte oder falsche Antwort ausgewählt wurde und einen booleschen Wert an die Dialogsteuerung weiter gibt. Darüber hinaus wurde die Funktion *inputCallbackfn* so modifiziert, dass Volkers Dialog jederzeit (außer innerhalb des Quiz, da dies die Auswertung stören und nur wenig sinnführend wäre) durch einen Freitext-Input unterbrochen werden kann. Der Freitext wird nach vorher festgelegten Schlüsselwörtern durchsucht und der Dialog bei einem Treffer neu ausgerichtet.

# 4. Inbetriebnahme und Nutzung

Im folgenden soll beschrieben werden, wie der Viezbot auch offline und unabhängig von Heroku auf dem eigenen PC verwendet werden kann. Hierzu muss zunächst RoR, sowie postgresql für das eigene Betriebssystem installiert werden. Darüber hinaus ist der Viezbot plattformunabhängig. Sind alle nötigen Abhängigkeiten installiert, muss sodann eine Datenbank namens viezdata in postgresql erzeugt werden. Danach wird diese mit dem Befehl *rails db:seed* mit Daten befüllt. Sodann kann der Viezbot mit *rails server* gestartet werden. Gibt man die erscheinende URL nun im Browser an, öffnet sich das Chatfenster und die Konversation mit Volker kann beginnen.