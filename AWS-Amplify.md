> [!NOTE]
> Das Deployment dieses Projektes wurde mit AWS Amplify umgesetzt. Es übernimmt das automatisierte builden und deployen des Projektes. Die Test müssen jedoch weiterhin als Pipeline laufen.

# Idee

[AWS Amplify](https://aws.amazon.com/amplify/) ist eine umfassende Full-Stack-Lösung zur Bereitstellung von Anwendungen. Es ermöglicht eine einfache und automatische Erstellung und Bereitstellung von Anwendungen, einschliesslich Backend-Diensten. Darüber hinaus bietet AWS Amplify Funktionen wie `Monitoring`, `Access Control`, `Secrets`, `Functions` und mehr.

![4_Commit-collaborate-ship_2x (1) 4c0f8726ca3461e51634ac84f6ab7425b13df4be](https://github.com/user-attachments/assets/6723ce85-9bd0-43f9-a9df-a0a96855dab3) Quelle Bild: AWS

Anstatt nochmals ein Dockerfile zu builden, dieses in eine Registry zu pushen und danach davon mit einem (bspw.) ECS zu deployen, wurde uns vorgeschlagen [Netlify](https://www.netlify.com/) zu verwenden. Wir alle kannten dieses Tool jedoch bereits und haben uns entschieden was neues auszuprobieren.

# AWS Amplify Architektur

![image](https://github.com/user-attachments/assets/e69c34e6-d83b-4360-9cd0-ccd3c0e86e56) Quelle Bild: https://www.beabetterdev.com/2021/09/22/what-is-aws-amplify/

AWS Amplify verwendet im Hintergrund verschiedene Services.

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

Wärend des Entwickeln und lesen der Dokumentation, haben wir jedoch auch herausgefunden, dass die Dependencies für ein Amplify Gen 2 Projekt mit dem folgenden Befehl erstellt werden können (typescript ist optional):

```
npm add --save-dev @aws-amplify/backend@latest @aws-amplify/backend-cli@latest typescript
```

Bei der manuellen Installation, muss man jedoch beachten, dass man die Dateien dann manuell erstellen muss:

```
├── amplify/
│   ├── auth/
│   │   └── resource.ts
│   ├── data/
│   │   └── resource.ts
│   ├── backend.ts
│   ├── tsconfig.json
│   └── package.json
├── node_modules/
├── .gitignore
├── package-lock.json
├── package.json
└── tsconfig.json
```

## Entwicklung der AWS Amplify Function

Um die Daten zu serven, haben wir versucht eine Function zu erstellen, die über einen Endpoint die `db.json` Datei ausliest und served. Da AWS Amplify im Hintergrund für das Hosting andere Services verwendet und die Functions auf AWS Lambdas basieren, bräuchte man einen Lambda Layer um Files zu lesen. Dies war uns zu mühsam, da die Dokumentation erwähnte, dass man diesen Layer manuell erstellen muss.

Um es einfach zu halten, haben wir uns dann entschieden die Datenbank in der Function zu hardcoden.

### Function Resource

Um eine Function zu erstellen benötigt es ein `resource.ts` file im `amplify/functions/<function-name>/` Ordner. Diese beinhaltet die definition und die Referenz zum Handler.

```js
import { defineFunction } from "@aws-amplify/backend";

export const exampleFunction = defineFunction({
  name: "exampleFunction",
  entry: "./handler.ts",
});
```

### Function Handler

Der Handler führt die Logik der Function aus. Dieser befindet sich ideal im gleichen folder wie `resource.ts`, also `handler.ts`.

```js
import type { APIGatewayProxyResult, APIGatewayProxyEvent } from "aws-lambda";

export const handler = async (
  event: APIGatewayProxyEvent
): Promise<APIGatewayProxyResult> => {
  try {
    return {
      statusCode: 200,
      body: JSON.stringify({message: "Success!"})
    };
  } catch (err) {
    console.log(err);
    return {
      statusCode: 500,
      body: JSON.stringify({
        message: `Error ocurred: {err}`
      }),
    };
  }
};
```

### Function Resource Endpoint

AWS Amplify benötigt ein Hauptfile `amplify/backend.ts`. Dort werden alle Resourcen (Functions, Data, Authentications, etc.) angegeben.

```js
import { defineBackend } from "@aws-amplify/backend";
import { tripsFunction } from "./functions/trips-function/resource";

const backend = defineBackend({
  tripsFunction,
});
```

Um die Lambda Funktion zu exposen, brauchte es jedoch noch ein API Gateway. (In der gleichen Datei definiert)

```js
import { Cors, LambdaIntegration, RestApi } from "aws-cdk-lib/aws-apigateway";
import { Stack } from "aws-cdk-lib";

const apiStack = backend.createStack("api-stack");
const restApi = new RestApi(apiStack, "RestApi", {
  restApiName: "myRestApi",
  deploy: true,
  defaultCorsPreflightOptions: {
    allowOrigins: Cors.ALL_ORIGINS,
    allowMethods: Cors.ALL_METHODS,
    allowHeaders: Cors.DEFAULT_HEADERS,
  },
});

// Add trips resource
const tripsLambdaIntegration = new LambdaIntegration(
  backend.tripsFunction.resources.lambda
);
const tripsPath = restApi.root.addResource("trips");
tripsPath.addMethod("GET", tripsLambdaIntegration);

backend.addOutput({
  custom: {
    API: {
      [restApi.restApiName]: {
        endpoint: restApi.url,
        region: Stack.of(restApi).region,
        apiName: restApi.restApiName,
      },
    },
  },
});
```

## Amplify auf AWS einrichten

### Deployment einrichten

![image](https://github.com/user-attachments/assets/626650bc-6ed6-40b5-9984-c43be147a239)

Nachdem ein Deployment erfolgreich gerunnt ist, sollte es wie folgt aussehen:

![image](https://github.com/user-attachments/assets/2637255c-3340-419f-a132-13f7e345b5ee)

### Lamdba Funktion URL

Bevor wir die URL der App als Environment Variable hinzufügen können, müssen wir diese erst kopieren.

![image](https://github.com/user-attachments/assets/ca83814f-05fa-4a05-9658-b407942d33fa)

### Environment Variable hinzufügen

![image](https://github.com/user-attachments/assets/3f18d076-a528-4f47-a6d1-34487dc0bad8)

(Url muss ohne '/' enden & ohne '/trips'!)

Danach muss nochmals ein Build gestartet werden, sodass die Variable auch verwendet wird.

![image](https://github.com/user-attachments/assets/3eb74ff7-6718-4e59-807b-dee1cd29f26b)

## Probleme mit AWS Academy

### Ungenügend Berechtigungen mit der Lab Role

Leider fehlt meinem Account Berechtigung, die Function mit AWS Amplify zu deployen und wir konnte nur das Frontend zum laufen bringen. Es hat jedoch mit unseren privaten Konten funktioniert.
