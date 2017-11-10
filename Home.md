Welcome to the JSF22Primefaces5 wiki!

## Introduction:
  This is a JSF 2.2 + Primefaces 5 Maven Project based on https://www.journaldev.com/2990/jsf-primefaces-tutorial. It uses 
  WildFly 10 and modified the pom.xml  to a single Java EE 7 jar.

## Requirements:

   * Java 8
   * Java EE 7 (JSF 2.2)
   * Maven 3.5.2
   * Primefaces 5.0
   * Eclipse Oxygen Release 4.7.0
   * WildFly 10.1.0.Final

## Steps:
    1. Configure Maven Window ->Preferences maven 3.5.2, set user settings to /conf/settings.xml 
    2. In Oxygen create a maven webapp  1.1 project
    3. fix Dynamic Web Module version problem by setting java to 1.8, jst.web to 3.0. (make sure jsf2.2 is    
        Check in project facet).  
    4. create a java folder under src/main and create packages and beans under them.
    5. create index.xhtml .
    6. Maven->update project 
    7. Run As-> Maven Clean
    8. Run As-> Maven install
    9. Run As-> Run on Server
    *note: add /faces to query

Project Structure:
