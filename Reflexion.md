# Anthony
Ich habe mich hauptsächlich mit den Unit Tests befasst. Ich habe zu jeder User Story einen Unit Test erstellt.

## Herausforderungen
Anfangs hatte ich Probleme mit der Erstellung der Unittests, da es keine Service Klassen mit den Funktionalitäten gibt, sondern diese direkt im Component implementiert wurden. Daher musste ich die Components direkt laden und die Funktionalitäten so testen. Dabei musste ich extrem aufpassen, dass diese Tests abgekapselt von einander bleiben und nicht durch andere Tests oder Funktionalitäten beeinflusst werden. Bei manchen Tests musste ich auf die Daten warten. Dies hat ebenfalls zu Timing Problemen geführt. Doch Giuliano konnte dies auf dem ersten Test erfolgreich implementieren. Danach habe ich seine Lösung für die anderen Tests übernommen.

## Erreichte Ziele
Ich konnte alle Unittests erfolgreich implementieren. Die Tests laufen unabhängig von einander und fokussieren sich auf eine einzige Funktionalität. Alle Tests sind grün. Ich konnte die Tests erzwingen auf die Asynchronen Calls zu warten, wo nötig.

## Fazit
Das Test war sehr erfolgreich. Wir konnten in der Gruppe die Aufgaben gut aufteilen. Dank der guten Planung waren wir sehr effizient. Dies führte dazu, dass wir bereits vor Abgabefrist fertig wurden. Ebenfalls konnte ich viel über das Testing Framework Jest lernen. Wir haben uns dies kurz im Unterricht angeschaut, jedoch konnte ich dank diesem Projekt meine Lücken füllen.

# Giuliano
## Herausforderungen
Ich war für die Erstellung der E2E Testes und Komponententests verantwortlich. Beide Testvarianten habe ich mit Cypress entwickelt. Dabei gab es bei der Erstellung dieser Tests einige Probleme mit den asynchronen API-Calls. Ausserdem gab es Probleme mit dem Referenzieren von Elementen, wenn die View noch nicht geladen hat. 
Zudem mussten wir im Team zuerst einige Funktionen verbessern, bevor die ganze Applikation einwandfrei funktionierte und wir beginnen konnten mit dem Testen. 
## Erreichte Ziele
Ich konnte erfolgreich alle Use Cases mit allen Testvarianten abdecken. Alle Tests sind grün und werden in der Pipeline automatisch ausgeführt, um unsere Umsetzung sicherzustellen. Darüber hinaus war ich in der Lage, die Tests mit eigenen "Custom Commands" auszustatten, um die Codequalität auf ein anderes Level zu heben. 
## Fazit
Das Projekt war aus meiner Sicht ein voller Erfolg. Wir konnten im Team alle unsere Ziele erreichen. Ausserdem haben wir mit unserem deployment die Anforderungen übertroffen. Abschliessend kann ich sagen, dass wir als Team gut zusammengearbeitet haben und ein tolles Produkt erstellen konnten.  
# Noah