# Rollen und Verantwortlichkeiten
**@GiulanoGia** - Developer | End-to-End Tests & Component Tests  
**@007anthony** - Developer | Unit  
**@Nevah05** - Owner | CI/CD Pipelines  

# Testumgebung
- **Unit Testing**: Jest  
- **Component Testing**: Cypress  
- **E2E Testing**: Cypress

# Ziele der Tests
- **Unit Tests**: Testen der einzelnen Funktionen und Methoden
- **Component Tests**: Testen der Komponenten und deren Interaktionen 
- **E2E Tests**: Testen der Applikation von Anfang bis Ende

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

# Testfälle (für E2E Tests)
| TestID | Vorbedingungen | Eingaben | erwartetes Ergebnis | Nachbedingungen |
|--------|----------------|----------|---------------------|-----------------|
| 1      |   Der Benutzer ist auf der default Route und der JSON-server ist am laufen und verfügbar.           |   Keine Eingaben sind nötig.       |  Der Benutzer kann zwei  Business Trips sehen.                |  Zwei  Business Trips sind in der Trips-Catalog Liste zu sehen.               |
| 2      |  Die  Business Trips sind einem Monat zugeteilt, welcher auch im Dropdown für den Benutzer auswählbar ist.              |  Monat 'Januar' auswählen.        |  Es wird nur ein  Business Trip angezeigt.                   |  Der  Business Trip ist nur im Monat Januar verfügbar.               |
| 3      |  Der  Business Tripist ist nicht bereits in der Wishlist.              |   Business Trip mit der ID 0        |   Es wird der  Business Trip mit der ID 0 in der Wishlist angezeigt.                  |  Der Business Trip mit der ID 0 ist in der Wishlist. Es können nicht zwei Business Trips mit der gleichen ID in der Liste sein.               |
| 4      |   Es ist bereits ein Business Trip der Wishlist hinzugefügt worden.             |  Business Trip mit der ID 0        |  Der bereits hinzugefügte Business Trip wird nicht mehr in der Wishlist angezeigt.                   | Es ist kein Business Trip in der Wishlist zu sehen.                | 
| 5      | Es sind mindestens zwei Business Trips in der Wishlist.                | Keine Eingaben sind nötig.         |    Alle hinzugefügten Business Trips wurden in der Wishlist gelöscht.                   |   Die Wishlist ist leer.              |
| 6      |   Es ist bereits ein Busniess Trip hinzugefügt worden.             | Business Trip mit der ID 0         |  Es kann kein Business mit der ID 0 zu der Wishlist hinzugefügt werden                   |  Der Business Trip mit der ID 0 ist nur einmal in der Wishlist verfügbar.               |

# Testprotokoll
## E2E Tests 
| TestID | Testfall | Status (Ergebnis) | Datum | Tester |
|--------|----------|-------------------|-------|--------|
| 1      |  Ich als Benutzer kann alle Business Trips sehen        |  passed  :white_check_mark:                 |  12.12.2024     |   @GiulanoGia    |
| 2      |  Ich als Benutzer kann die Liste mit Business Trips nach Monat filtern        |  passed  :white_check_mark:                 | 12.12.2024      |   @GiulianoGia     |
| 3      | Ich als Benutzer kann einen Business Trip zu meiner Wishlist hinzufügen.         |  passed  :white_check_mark:                    |  12.12.2024     |  @GiulianoGia      |
| 4      |  Es ist bereits ein Business Trip der Wishlist hinzugefügt worden.        |  passed  :white_check_mark:                 |  12.12.2024     |  @GiulianoGia      |
| 5      | Ich als Benutzer kann alle Business Trips aus meiner Wishlist entfernen.         |  passed  :white_check_mark:                 |  12.12.2024     |  @GiulianoGia      |
| 6      |  Ich als Benutzer kann jeden Business Trip nur einmal in die Wishlist packen.        |  passed  :white_check_mark:                  |  12.12.2024     | @GiulianoGia       |

## Unit Tests 
| TestID | Testfall                                                                 | Status (Ergebnis) | Datum      | Tester      |
|--------|--------------------------------------------------------------------------|-------------------|------------|-------------|
| 1      | Ich als Benutzer kann alle Business Trips sehen                          | passed ✅         | 12.12.2024 | @007anthony |
| 2      | Ich als Benutzer kann die Liste mit Business Trips nach Monat filtern    | passed ✅         | 12.12.2024 | @007anthony |
| 3      | Ich als Benutzer kann einen Business Trip zu meiner Wishlist hinzufügen. | passed ✅         | 12.12.2024 | @007anthony |
| 4      | Ich als Benutzer kann einen Business Trip aus meiner Wishlist entfernen  | passed ✅         | 12.12.2024 | @007anthony |
| 5      | Ich als Benutzer kann alle Business Trips aus meiner Wishlist entfernen. | passed ✅         | 12.12.2024 | @007anthony |
| 6      | Es ist bereits ein Business Trip hinzugefügt worden.                     | passed ✅         | 12.12.2024 | @007anthony |

## Component Tests
| TestID | Testfall | Status (Ergebnis) | Datum | Tester |
|--------|----------|-------------------|-------|--------|
| 1      | Ich als Benutzer kann alle Business Trips sehen                          | passed ✅         | 12.12.2024 | @GiulianoGia |
| 2      | Ich als Benutzer kann die Liste mit Business Trips nach Monat filtern    | passed ✅         | 12.12.2024 | @GiulianoGia |
| 3      | Ich als Benutzer kann einen Business Trip zu meiner Wishlist hinzufügen. | passed ✅         | 12.12.2024 | @GiulianoGia |
| 4      | Ich als Benutzer kann einen Business Trip aus meiner Wishlist entfernen  | passed ✅         | 12.12.2024 | @GiulianoGia |
| 5      | Ich als Benutzer kann alle Business Trips aus meiner Wishlist entfernen. | passed ✅         | 12.12.2024 | @GiulianoGia |
| 6      | Es ist bereits ein Business Trip hinzugefügt worden.                     | passed ✅         | 12.12.2024 | @GiulianoGia |


# Testabdeckung 
Wir haben uns entschieden, dass wir 100% Testabdeckung auf unsere User Stories erreichen wollen. Dafür haben wir drei verschiedene Testarten definiert. 


