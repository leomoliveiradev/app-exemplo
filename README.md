# App Exemplo

## Visao geral
Repo de exemplo que consome a Shared Library `company-lib` e define o fluxo por `jenkins.yml`.

## Estrutura
- `Jenkinsfile` chama `companyFlow()`.
- `jenkins.yml` define comandos de build/test/deploy.
- `infra/homolog/` e `infra/prod/` docker-compose para deploy local.

## Jenkinsfile
```groovy
@Library('company-lib') _

companyFlow()
```

## Deploy local (exemplo)
- Homolog: `http://localhost:8081`
- Producao: `http://localhost:8082`

Os comandos de deploy estao em `jenkins.yml` e usam `docker compose`.
