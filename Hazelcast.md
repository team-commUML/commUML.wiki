# Hazelcast
1.  	Was ist Hazelcast
2. 	Wie nutzen wir Hazelcast
3.  	Quellen

## 1.Was ist Hazelcast
Hazelcast ist ein OpenSource in Memory Data grid, welches auf Java basiert.
Was ist ein IMDG? 
Kurz: Über verschiedene Server verteilt werden die Daten nicht auf Festplatte, sondern nur im RAM gehalten – wodurch alles viel schneller ist. 
![](http://imgur.com/a/xJpSQ)
![](https://picload.org/image/rdarpiod/hazelcast.jpg)
![](https://img1.picload.org/image/rdrpgwgr/clientserver.png)
 
Die Grafik hier veranschaulicht wie Hazelcast funktioniert. Hazelcast besteht aus vielen Nodens (mit einer primary node, dem songennanten leader) in einem Cluster.  
Da wir mit unserem Projekt ja viele Zugriffe auf die gleiche Datenbank haben, aber hätten wir keine Hazelcast Schicht dazwischen, würden ja lese/schreibe Operationen immer blockieren oder zu Persistenzproblemen führen.   Mit Hazelcast erzeugen wir eine Gruppe(Cluster), in das jeder Anwender, wenn er auf unsere URL geht, hinzugefügt wird.   Innerhalb des Clusters organisiert Hazelcast sich selbst und durch diese Architektur erreichen wir schnelle Zugriffe und diese auch „parallel“.   Hazelcast erweitert die Java Concurrent APIs um APIS, die für extra für Zugriffe von verschiedenen Servern/Rechnern gemacht wurden.  
Auf der [HazelcastWebsite](www.hazelcast.org) könnt ihr euch die beiden Videos(beide <5 min) ansehen, falls der Text hier nicht verständlich war.


## 2. Wie nutzen wir Hazelcast
Hazelcast hat eine .war file die wir auf unserem tomcat-Server spielen können, um es dort zu verwalten.
In Java wird einfach die Hazelcast .jar (um die 5MB) hinzugefügt und schon kann man die Hazelcast APIs nutzen.

## 3.Quellen
[Getting Started](https://hazelcast.org/getting-started/)  
[Was ist ein IMDG?](http://whatis.techtarget.com/definition/in-memory-data-grid)  
[Hazelcast Persistenz erklärt](https://www.packtpub.com/books/content/what-hazelcast)  

