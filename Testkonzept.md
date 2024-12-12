# Rollen und Verantwortlichkeiten
**@GiulanoGia** - Developer | End-to-End Tests  
**@007anthony** - Developer | Unit/Component Tests  
**@Nevah05** - Owner | CI/CD Pipelines

# Testumgebung
**Unit Testing**: Jest  
**Component Testing**: Cypress  
**E2E Testing**: Cypress

# Infrastruktur
JSON-Server -> backend
React App -> frontend
Die Applikation wird auf Netlify deployed. Die Pipeline wird mit Github Actions realisiert. Das Artefakt des buildes wird auf der Github Registry hinterlegt. Die Tests werden automatisiert auf der Pipeline ausgeführt, sobald der Build Prozess getriggert wird.

# Test Cases
| TestID | User Story                                                                   | Erwartetes Ergebnis                               |
|--------|------------------------------------------------------------------------------|---------------------------------------------------|
| 1      | Ich als Benutzer kann alle Business Trips sehen                              | Es werden mir alle 3 Business Trips angezeigt     |
| 2      | Ich als Benutzer kann die Liste mit Business Trips nach Monat filtern        | Im Februar werden alle 2 Business Trips angezeigt |
| 3      | Ich als Benutzer kann einen Business Trip zu meiner Wishlist hinzufügen.     | Wenn auf den "Add to Wishlist"-Button gedrückt wird, wird der Business Trip auf der Wishlist ersichtlich. |
| 4      | Ich als Benutzer kann einen Business Trip aus meiner Wishlist entfernen.     | Wenn der "delete Item"-Button gedrückt wird, dann wird der Business Trip aus der Wishlist entfernt. |
| 5      | Ich als Benutzer kann alle Business Trips aus meiner Wishlist entfernen.     | Wenn der "empty wishlist"-Button gedrückt wird, dann werden alle Business Trips aus der Wishlist entfernt. |
| 6      | Ich als Benutzer kann jeden Business Trip nur einmal in die Wishlist packen. | Wenn ein Business Trip bereits auf der Wishlist enthalten ist, dann wird bei erneutem drücken des "Add to Wishlist"-Buttons eine Fehlermeldung angezeigt. |

# Testfälle 
## Testfälle für E2E Tests
| TestID | Vorbedingungen | Eingaben | erwartetes Ergebnis | Nachbedingungen |
|--------|----------------|----------|---------------------|-----------------|
| 1      |                |          |                     |                 |
| 2      |                |          |                     |                 |
| 3      |                |          |                     |                 |
| 4      |                |          |                     |                 |
| 5      |                |          |                     |                 |
| 6      |                |          |                     |                 |

## Testfälle für Unit Tests
| TestID | Vorbedingungen | Eingaben | erwartetes Ergebnis | Nachbedingungen |
|--------|----------------|----------|---------------------|-----------------|
| 1      |                |          |                     |                 |
| 2      |                |          |                     |                 |
| 3      |                |          |                     |                 |
| 4      |                |          |                     |                 |
| 5      |                |          |                     |                 |
| 6      |                |          |                     |                 |


## Testfälle für Component Tests
| TestID | Vorbedingungen | Eingaben | erwartetes Ergebnis | Nachbedingungen |
|--------|----------------|----------|---------------------|-----------------|
| 1      |                |          |                     |                 |
| 2      |                |          |                     |                 |
| 3      |                |          |                     |                 |
| 4      |                |          |                     |                 |
| 5      |                |          |                     |                 |
| 6      |                |          |                     |                 |


# Testprotokoll
## E2E Tests 
| TestID | Testfall | Status (Ergebnis) | Datum | Tester |
|--------|----------|-------------------|-------|--------|
| 1      |          |                   |       |        |
| 2      |          |                   |       |        |
| 3      |          |                   |       |        |
| 4      |          |                   |       |        |
| 5      |          |                   |       |        |
| 6      |          |                   |       |        |

## Unit Tests 
| TestID | Testfall | Status (Ergebnis) | Datum | Tester |
|--------|----------|-------------------|-------|--------|
| 1      |          |                   |       |        |
| 2      |          |                   |       |        |
| 3      |          |                   |       |        |
| 4      |          |                   |       |        |
| 5      |          |                   |       |        |
| 6      |          |                   |       |        |

## Component Tests
| TestID | Testfall | Status (Ergebnis) | Datum | Tester |
|--------|----------|-------------------|-------|--------|
| 1      |          |                   |       |        |
| 2      |          |                   |       |        |
| 3      |          |                   |       |        |
| 4      |          |                   |       |        |
| 5      |          |                   |       |        |
| 6      |          |                   |       |        |


# Testabdeckung 
Wir haben uns entschieden, dass wir 100% Testabdeckung auf unsere User Stories erreichen wollen. Dafür haben wir drei verschiedene Testarten definiert. 


