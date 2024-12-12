# Übersicht

![CICD_DiagramM450-324 drawio](https://github.com/user-attachments/assets/8edd8690-e01f-4b28-acef-700e072a23e2)

# CI-Pipelines

Die Continuous Integration (CI) ist mit einer Pipeline umgesetzt. [.github/workflows/test.yaml](https://github.com/Nevah5/m450-324-biztrips/blob/main/.github/workflows/test.yaml)

In dieser Pipeline werden folgende Tests ausgeführt:

- Unit Tests (`npm run test`)
- Component Tests (`npm run test-component`)
- End-to-end Tests (`npm run test-e2e`)

Um ein wenig Resourcen und Strom zu sparen, triggern diese Tests wenn andere paths als folgende gepusht wurden:

- README.md
- LICENSE
- CODEOWNERS
- .gitignore
- .github/**
- amplify/**

# CD-Pipelines

Der komplette Continuous Deployment Teil dieses Projektes übernimmt [AWS Amplify](https://github.com/Nevah5/m450-324-biztrips/wiki/AWS-Amplify).
