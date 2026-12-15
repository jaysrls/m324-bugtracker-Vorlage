# Aufgabe 02 - Parent-POM

## Umsetzung

- Neuer Branch: `feature/parent-pom`
- Der Parent erbt von `spring-boot-starter-parent` 3.3.3.
- Der Parent hat jetzt alle 4 Module: eureka-server, UserManagement3, TicketManagement3, ApplicationCatalog3.
- Alle Module erben von `ch.clip:bugtracker`.
- Der Parent definiert zentral:
  - `java.version` = 17
  - `spring-cloud.version` = 2023.0.3
  - die `spring-cloud-dependencies`-BOM in `dependencyManagement`
  - `h2.version` = 2.3.232
- In den Modulen entfernt:
  - alle `<version>`-Angaben bei h2, data-jpa, data-rest, eureka-client und spring-cloud-commons
  - `java.version`, `spring-cloud.version` und die eigene BOM
  - die doppelte Actuator-Dependency (sie stand im alten Parent, der neue Parent hat keine `<dependencies>` mehr)
- ApplicationCatalog3 heisst jetzt `ApplicationCatalog3` (vorher `bugtracker`). groupId und Version kommen vom Parent.

## Entscheidung: Gemeinsame Abhängigkeiten

Actuator und Eureka-Client stehen nicht im Parent. Der Parent hat gar keinen `<dependencies>`-Block.

Begründung: Alles in `<dependencies>` im Parent erben alle Module. Der eureka-server ist ein Eureka-Server und kein Client. Er braucht weder JPA noch H2 noch den Eureka-Client. Darum steht jede Abhängigkeit in dem Modul, das sie braucht. Nur Versionen werden zentral verwaltet.

## Kontrolle

`./mvnw clean verify` im Parent: Parent und alle 4 Module melden SUCCESS.

```
bugtracker ............ SUCCESS
eureka-server ......... SUCCESS
UserManagement3 ....... SUCCESS
TicketManagement3 ..... SUCCESS
ApplicationCatalog3 ... SUCCESS
```

Die Versionen sind gleich geblieben (h2 2.3.232, eureka-client 4.1.3, spring-cloud-commons 4.1.4).

## Teilbuild

`./mvnw -pl TicketManagement3 -am clean package`

- `-pl` baut nur das angegebene Modul.
- `-am` (also make) baut zusätzlich alle Module, von denen es abhängt. Hier ist das der Parent.
- Ohne `-am` wird nur TicketManagement3 gebaut. Die anderen Module müssen dann schon im lokalen Repository (`~/.m2`) liegen.
- Das Ergebnis ohne `-am`: Der Build klappt trotzdem. TicketManagement3 braucht heute nur den Parent, und den findet Maven über `../pom.xml`. Sobald ein Modul von einem anderen Modul abhängt, ist `-am` nötig.

## Commit

`build: einheitlicher Parent, eureka-server als Modul`

## Screenshots

- Reactor Summary von `./mvnw clean verify` (alle Module SUCCESS)
- Ausgabe von `./mvnw -pl TicketManagement3 -am clean package`
- `git log` mit dem Commit
