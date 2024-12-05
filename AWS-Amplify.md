Das Deployment dieses Projektes wurde mit AWS Amplify umgesetzt.

# Idee

[AWS Amplify](https://aws.amazon.com/amplify/) ist eine umfassende Full-Stack-Lösung zur Bereitstellung von Anwendungen. Es ermöglicht eine einfache und automatische Erstellung und Bereitstellung von Anwendungen, einschließlich Backend-Diensten. Darüber hinaus bietet AWS Amplify Funktionen wie `Monitoring`, `Access Control`, `Secrets`, `Functions` und mehr.

![4_Commit-collaborate-ship_2x (1) 4c0f8726ca3461e51634ac84f6ab7425b13df4be](https://github.com/user-attachments/assets/6723ce85-9bd0-43f9-a9df-a0a96855dab3)

Anstatt nochmals ein Dockerfile zu builden, dieses in eine Registry zu pushen und danach davon mit einem (bspw.) ECS zu deployen, wurde uns vorgeschlagen [Netlify](https://www.netlify.com/) zu verwenden. Wir alle kannten dieses Tool jedoch bereits und haben uns entschieden was neues auszuprobieren.

# Schätzung der Kosten

Die Kosten von AWS Amplify für ein sehr kleines Projekt, sind sehr minimal. Auf dem [AWS Calculator für den AWS Amplify Service](https://calculator.aws/#/createCalculator/Amplify) kann man die Parameter des Servers eingeben, um eine Schätzung zu erhalten. Für unsere Schätzung haben wir folgende Parameter verwendet:

| Parameter | Anzahl | Einheit | Kosten pro Einheit | Total |
| --------- | ---- | --------- | ------------------------ | ----------- |
| Number of build minutes | 20 | per Month | 0.01 USD | 0.20 USD |
| Data stored per month | 5 | GB | 0.023 USD | 0.12 USD |
| Data served per month | 1 | GB | 0.15 USD | 0.15 USD |
| Number of SSR requests | 0 | | | 0 USD |
| Duration of each request | 500 | in ms | | 0 USD |
| **TOTAL** | | | | **0.47 USD** |

Ein Build mit AWS Aplify dauert ungefähr 2 Minuten. So können wir monatlich bis zu 10 Mal deployen um unsere Schätzung zu erreichen. Bei der Speicherung und "Lieferung" der Daten haben wir es grob versucht einzuschätzen. Und da unsere React Applikation ohne SSR ([Server Side Rendering](https://en.wikipedia.org/wiki/Server-side_scripting)) agiert, brauchen wir keine Kosten einzuberechnen, wie auch die Zeit der requests, da diese SSR abhängig sind.

# Technische Umsetzung

> [!NOTE]
> Dieser Abschnitt ist noch in Arbeit!

## Voraussetzungen

Bevor wir mit der richtigen, technischen Umsetzung beginnen konnten, mussten wir erst den Subfolder `amplify/` im Projekt erstellen. Dazu gibt es ein package, welches dies automatisch erstellt und gleichzeitig alle benötigten dependencies installiert: `npm create amplify@latest`

Beispiel Output:

```
Installing devDependencies:
 - @aws-amplify/backend
 - @aws-amplify/backend-cli
 - aws-cdk@^2
 - aws-cdk-lib@^2
 - constructs@^10.0.0
 - typescript@^5.0.0
 - tsx
 - esbuild

Installing dependencies:
 - aws-amplify
...
```

