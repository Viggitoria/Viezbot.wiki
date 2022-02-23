# 1. Projektvorstellung

Ziel des Projekts war es, einen Quizbot in Form einer Web-App zu programmieren. Der Quizbot sollte dabei Fragen rund um das Thema Viez stellen, da er im Rahmen eines Projekts der Digital Humanities in eine Website zum Thema [“Viez als regionales Kulturgut”](https://digitalviez.github.io/) eingebunden werden sollte. Zur Umsetzung des Projekts gehörten somit die Recherche über das Erstellen einer Web-App mit Ruby on Rails (RoR), das anschließende Hosten und eine Quiz-Architektur, die dem User suggerieren soll, er befinde sich in einem Chat mit einem Viez-Experten. 

# 2. Grundlagen

Im Folgenden soll kurz auf die Grundlagen zu unserem Viezbot eingegangen werden. Dazu stellt RoR das Grundgerüst der Web-App. RoR ist ein open source framework für die Webentwicklung, das sehr dynamisch nutzbar ist. Es wurde mit Ruby entwickelt, einer objektorientierten Programmiersprache ähnlich wie Python und Pearl, erlaubt aber auch die Nutzung anderer Programmiersprachen, die für die Webentwicklung gängige Standards darstellen. Für das Layout und das Grundgerüst des Chatablaufs wurde der Java Script (JS) Code der [chat-bubble](https://github.com/dmitrizzle/chat-bubble) implementiert und anschließend für unsere Zwecke modifiziert. 
Um die Web-App zu hosten, wurde die Cloud-Plattform [Heroku](https://www.heroku.com/home) verwendet, da sie mit Ruby Programmen kompatibel ist und kostenlos für eine gewisse Zeit an Stunden im Monat nutzbar ist. Damit der Code auch auf Heroku online gehen kann, muss allerdings ein verknüpftes Github Repository angelegt sein. So wird der Code automatisch in der Cloud aktualisiert.

# 3. Methodik und Installation

## 3.1. Ruby on Rails Setup

Die Installation und Inbetriebnahme von RoR ist bereits sehr detailliert auf der eigenen [Homepage von RoR](https://guides.rubyonrails.org/v5.0/getting_started.html) beschrieben. Deshalb wird an dieser Stelle lediglich darüber hinaus vorgestellt, wie RoR auf dem Mac installiert werden kann. Am einfachsten und effektivsten geht die Installation mit dem Paketmanager Homebrew. Mit brew install können alle nötigen Abhängigkeit installiert werden, um anschließend genau wie bei Windows auch mit gem install rails RoR zu installieren.

## 3.2. Datenbank

Da unser Chatbot das Quiz dynamisch erzeugen und dabei bei jedem Quiz-Durchlauf aus einem Pool von 20 Fragen jeweils 10 zufällig auswählen sollte, bot es sich an, alle Fragen, Antworten und Funfacts in einer Datenbank abzulegen.
Zur Erstellung des Datenbankschemas wurde die relationale Datenbank PostgreSQL wegen ihrer Kompatibilität mit Heroku einerseits und ihrer einfachen Handhabung, sowie Mächtigkeit und schnellen Performance andererseits gewählt. 
Vor der Erzeugung der Datenbank wurde zunächst ein ER-Diagramm entworfen, welches die jeweiligen Tabellen und ihre Attribute, sowie Schlüssel und Fremdschlüssel abbildet. Besonders wichtig war dabei die Verknüpfung zwischen der Question- und der Answer-Tabelle, welche in Abbildung 1 zu sehen ist.
 
![Viezbot ER Diagram(1)](https://user-images.githubusercontent.com/76204423/155406858-71cb2b32-a26d-44a3-942f-3b981ddd7c43.png)
<p align = "center">Abbildung 1</p>

