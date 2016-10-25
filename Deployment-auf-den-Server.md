# Deployment Guide commUML

### +++ wichtige Info zum Starten der App +++

Um unser projekt als War file verpacken zu können ist es wichtig dass die Hauptklasse von
SpringBootServletInitializer erbt, um die Konfigurationsmethode zu überschreiben.
Dies führt beim Starten der SpringBootApplication zu einem Fehler, da SpringBoot Probleme hat, 
die zugehörigen Klassen zu finden.

Damit dieser NoClassDefFoundError umgangen werden kann ist es wichtig, das Projekt über 
maven zu starten. Dies geht mit dem shell-befehl mvn spring-boot:run

In intellij könnt ihr dies so als run konfiguration einrichten:
run (im Menü) -> edit configurations -> + -> maven -> in command line eingeben: spring-boot:run -> fertig

### +++ wichtige info ende +++

Um das projekt auf den Server zu deployen tut ihr folgendes:

- Ihr führt im root-directory des projektes den shell befehl mvn package aus.
- Unter http://141.22.29.140/manager/html gebt ihr username und passwort ein und
 klickt ihr im tabelleneintrag mit dem slash (root-level) auf "undeploy"
- Auf der selben seite klickt ihr im Untermenü "War file to deploy" auf
"Choose war file" und wählt ROOT.war aus, die sich im unter <Projektordner>/target befindet
- Klickt auf "upload"
-Fertig :)

Wichtig ist, dass die Einträge 
  <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
            <scope>provided</scope>
   </dependency>
        
und `<packaging>war</packaging>`
in der pom.xml
unangetastet bleiben.
