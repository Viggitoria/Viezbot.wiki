# 1. Projektvorstellung

Ziel des Projekts war es, einen Quizbot in Form einer Web-App zu programmieren. Der Quizbot sollte dabei Fragen rund um das Thema Viez stellen, da er im Rahmen eines Projekts der Digital Humanities in eine Website zum Thema “Viez als regionales Kulturgut” eingebunden werden sollte. Zur Umsetzung des Projekts gehörten somit die Recherche über das Erstellen einer Web-App mit Ruby on Rails (RoR), das anschließende Hosten und eine Quiz-Architektur, die dem User suggerieren soll, er befinde sich in einem Chat mit einem Viez-Experten. 

# 2. Grundlagen

Im Folgenden soll kurz auf die Grundlagen zu unserem Viezbot eingegangen werden. Dazu stellt RoR das Grundgerüst der Web-App. RoR ist ein open source framework für die Webentwicklung, das sehr dynamisch nutzbar ist. Es wurde mit Ruby entwickelt, einer objektorientierten Programmiersprache ähnlich wie Python und Pearl, erlaubt aber auch die Nutzung anderer Programmiersprachen, die für die Webentwicklung gängige Standards darstellen. Für das Layout und das Grundgerüst des Chatablaufs wurde der Java Script (JS) Code der [chat-bubble](https://github.com/dmitrizzle/chat-bubble) implementiert und anschließend für unsere Zwecke modifiziert. 
Um die Web-App zu hosten, wurde die Cloud-Plattform Heroku verwendet, da sie mit Ruby Programmen kompatibel ist und kostenlos für eine gewisse Zeit an Stunden im Monat nutzbar ist. Damit der Code auch auf Heroku online gehen kann, muss allerdings ein verknüpftes Github Repository angelegt sein. So wird der Code automatisch in der Cloud aktualisiert.
