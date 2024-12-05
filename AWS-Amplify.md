Das deployment dieses Projektes wurde mit AWS Amplify umgesetzt.

# Kosten

Die Kosten von AWS Amplify für ein sehr kleines Projekt, sind sehr minimal. Auf dem [AWS Calculator für den AWS Amplify Service](https://calculator.aws/#/createCalculator/Amplify) kann man die Parameter des Servers eingeben, um eine Schätzung zu erhalten. Für unsere Schätzung haben wir folgende Parameter verwendet:

| Parameter | Anzahl | Einheit | Kosten pro Einheit | Total |
| --------- | ---- | --------- | ------------------------ | ----------- |
| Number of build minutes | 20 | per Month | 0.01 USD | 0.20 USD |
| Data stored per month | 5 | GB | 0.023 USD | 0.12 USD |
| Data served per month | 1 | GB | 0.15 USD | 0.15 USD |
| Number of SSR requests | 0 | - | - | 0 USD |
| Duration of each request (in ms) | 0 | - | - | 0 USD |
| **TOTAL** | | | | **0.47 USD** |

# Funktionalität AWS Amplify

- Übernimmt CD
- Mit GitHub Account Authorisiert
- Erkennt neue Commits -> Triggered CD
- Backend mit Functions
