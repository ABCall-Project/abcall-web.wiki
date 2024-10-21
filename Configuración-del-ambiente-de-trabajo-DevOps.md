# Configuración del ambiente de trabajo DevOps

## Parametrización de integración continua / despliegue continuo

| Artefacto               | Integración Continua / Despliegue Continuo|
| ------------------------| ----------------------------|
|[abcall-issues-api](https://github.com/ABCall-Project/abcall-issues-api)|[pipeline](https://github.com/ABCall-Project/abcall-issues-api/actions) |
|[abcall-customer-api](https://github.com/ABCall-Project/abcall-customer-api)|[pipeline](https://github.com/ABCall-Project/abcall-customer-api/actions)|
|[abcall-websocket-service](https://github.com/ABCall-Project/abcall-websocket-service)|[pipeline](https://github.com/ABCall-Project/abcall-websocket-service/actions)|
|[abcall-payment-api](https://github.com/ABCall-Project/abcall-payment-api)|[pipeline](https://github.com/ABCall-Project/abcall-payment-api/actions)|
|[abcall-app](https://github.com/ABCall-Project/abcall-app)|[pipeline](https://github.com/ABCall-Project/abcall-app/actions)|
|[abcall-auth-api](https://github.com/ABCall-Project/abcall-auth-api)|[pipeline](https://github.com/ABCall-Project/abcall-auth-api/actions)|
|[abcall-web](https://github.com/ABCall-Project/abcall-web)|[pipeline](https://github.com/ABCall-Project/abcall-web/actions)|
|[abcall-bff](https://github.com/ABCall-Project/abcall-bff)|[pipeline](https://github.com/ABCall-Project/abcall-bff/actions)|
|[abcall-api](https://github.com/ABCall-Project/abcall-api)||
|[abcall-notifications-api](https://github.com/ABCall-Project/abcall-notifications-api)||
|[abcall-reports-api](https://github.com/ABCall-Project/abcall-reports-api)|[pipeline](https://github.com/ABCall-Project/abcall-reports-api/actions)|

## Sprint Backlog y asignación por integrante

[Sprint Board](https://miso-projects.atlassian.net/jira/software/c/projects/ABC/boards/4)

[Sprint Backlog](https://miso-projects.atlassian.net/jira/software/c/projects/ABC/boards/4/backlog?epics=visible)

## Commits / pullrequest

| Artefacto               | Commits                     | Pullrequests                |
| ------------------------| ----------------------------| ----------------------------|
|[abcall-issues-api](https://github.com/ABCall-Project/abcall-issues-api)|[commits](https://github.com/ABCall-Project/abcall-issues-api/commits/develop/) | [pullrequests](https://github.com/ABCall-Project/abcall-issues-api/pulls?q=is%3Apr+is%3Aclosed) |
|[abcall-customer-api](https://github.com/ABCall-Project/abcall-customer-api)|[commits](https://github.com/ABCall-Project/abcall-customer-api/commits/develop/)|[pullrequests](https://github.com/ABCall-Project/abcall-customer-api/pulls?q=is%3Apr+is%3Aclosed) |
|[abcall-websocket-service](https://github.com/ABCall-Project/abcall-websocket-service)|[commits](https://github.com/ABCall-Project/abcall-websocket-service/commits/develop/)|[pullrequests](https://github.com/ABCall-Project/abcall-websocket-service/pulls?q=is%3Apr+is%3Acloseds) |
|[abcall-payment-api](https://github.com/ABCall-Project/abcall-payment-api)|[commits](https://github.com/ABCall-Project/abcall-payment-api/commits/develop/)|[pullrequests](https://github.com/ABCall-Project/abcall-payment-api/pulls?q=is%3Apr+is%3Aclosed) |
|[abcall-app](https://github.com/ABCall-Project/abcall-app)|[commits](https://github.com/ABCall-Project/abcall-app/commits/develop/)|[pullrequests](https://github.com/ABCall-Project/abcall-app/pulls?q=is%3Apr+is%3Aclosed) |
|[abcall-auth-api](https://github.com/ABCall-Project/abcall-auth-api)|[commits](https://github.com/ABCall-Project/abcall-auth-api/commits/develop/)|[pullrequests](https://github.com/ABCall-Project/abcall-auth-api/pulls?q=is%3Apr+is%3Aclosed) |
|[abcall-web](https://github.com/ABCall-Project/abcall-web)|[commits](https://github.com/ABCall-Project/abcall-web/commits/develop/)|[pullrequests](https://github.com/ABCall-Project/abcall-web/pulls?q=is%3Apr+is%3Aclosed) |
|[abcall-bff](https://github.com/ABCall-Project/abcall-bff)|[commits](https://github.com/ABCall-Project/abcall-bff/commits/develop/)|[pullrequests](https://github.com/ABCall-Project/abcall-bff/pulls?q=is%3Apr+is%3Aclosed) |
|[abcall-api](https://github.com/ABCall-Project/abcall-api)|[commits](https://github.com/ABCall-Project/abcall-api/commits/main/)| [pullrequests](https://github.com/ABCall-Project/abcall-api/pulls) |
|[abcall-notifications-api](https://github.com/ABCall-Project/abcall-notifications-api)|[commits](https://github.com/ABCall-Project/abcall-notifications-api/commits/develop/)|[pullrequests](https://github.com/ABCall-Project/abcall-notifications-api/pulls) |
|[abcall-reports-api](https://github.com/ABCall-Project/abcall-reports-api)|[commits](https://github.com/ABCall-Project/abcall-reports-api/commits/develop/)|[pullrequests](https://github.com/ABCall-Project/abcall-reports-api/pulls?q=is%3Apr+is%3Aclosed) |

## Flujo de trabajo y estrategia de versionamiento


Se usa estrategia feature branches o git flow y es el siguiente

1. Se debe crear un PR desde la rama feature a develop y deben existir 2 aprobadores como máximo.

2. Luego de develop a main/master debe hacerse otro PR de develop a main con maximo 1 aprobador

3. Finalmente este ultimo PR deberá hacer el despliegue a producción.

## Ejecución de pruebas

Se ha iniciado la implementación de pruebas unitarias en los repositorios de cada artefacto construido como parte del flujo de CI.

* abcall-issues-api

<img width="1054" alt="image" src="https://github.com/user-attachments/assets/bd5a17db-0e7d-4b2e-b4c0-70a63bb84302">


* abcall-websocket-service

<img width="1062" alt="image" src="https://github.com/user-attachments/assets/e3330675-7b21-49a1-b59d-53dac496a222">

* abcall-payment-api

<img width="978" alt="image" src="https://github.com/user-attachments/assets/0c8486fa-32d9-432c-b685-67d7c88224c2">

* abcall-bff

<img width="965" alt="image" src="https://github.com/user-attachments/assets/1dcc3797-6835-49cc-ab64-59321eff927f">

* abcall-reports-api

<img width="1035" alt="image" src="https://github.com/user-attachments/assets/783f2ec0-cfad-4ea4-8236-798a7f8b6931">


* abcall-web

![image](https://github.com/user-attachments/assets/e52f1e46-9c23-4300-a1b0-79406be586a1)

