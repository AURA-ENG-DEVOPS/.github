# AURA-ENG-DEVOPS

Padrões compartilhados de GitHub Actions para as aplicações da Aura Minerals.

Este repositório centraliza o workflow reutilizável de deploy com Docker Compose e o template que gera o workflow inicial de uma aplicação. A aplicação continua responsável pelo seu Dockerfile, Compose, environments, secrets e configuração específica do serviço.

## Conteúdo

| Caminho | Finalidade |
|---|---|
| [`.github/workflows/deploy-docker-compose.yml`](.github/workflows/deploy-docker-compose.yml) | Workflow reutilizável que prepara o host, grava arquivos de runtime, constrói, publica e atualiza um serviço Docker Compose. |
| [`workflow-templates/deploy-docker-compose.yml`](workflow-templates/deploy-docker-compose.yml) | Workflow inicial disponível em **Actions > New workflow** para um novo repositório. |
| [`workflow-templates/deploy-docker-compose.properties.json`](workflow-templates/deploy-docker-compose.properties.json) | Metadados que controlam o nome, a categoria e a sugestão do template. |
| [`repo-app-template`](https://github.com/AURA-ENG-DEVOPS/repo-app-template) | Template completo de aplicação, com Dockerfile, Compose, documentação e automação de environments. |

## Como usar

Em um repositório de aplicação, o workflow consumidor chama o reusable por job. O exemplo abaixo mantém a promoção por branches e seleciona um serviço diferente para cada ambiente:

```yaml
name: Deploy da aplicação

on:
  push:
    branches: [dev, hml, main]
  workflow_dispatch:

permissions:
  contents: read
  packages: write

jobs:
  deploy-dev:
    if: github.ref == 'refs/heads/dev'
    uses: AURA-ENG-DEVOPS/.github/.github/workflows/deploy-docker-compose.yml@main
    with:
      environment: dev
      runner_label: runner-devhml
      service: minha-aplicacao-dev

  deploy-hml:
    if: github.ref == 'refs/heads/hml'
    uses: AURA-ENG-DEVOPS/.github/.github/workflows/deploy-docker-compose.yml@main
    with:
      environment: hml
      runner_label: runner-devhml
      service: minha-aplicacao-hml

  deploy-prd:
    if: github.ref == 'refs/heads/main'
    uses: AURA-ENG-DEVOPS/.github/.github/workflows/deploy-docker-compose.yml@main
    with:
      environment: prd
      runner_label: runner-prd
      service: minha-aplicacao-prd
```

Os jobs que chamam um workflow reutilizável não definem `runs-on`. O runner é escolhido pelo input `runner_label`. Passe secrets explicitamente pelos slots declarados pelo reusable; não use `secrets: inherit`:

```yaml
    secrets:
      runtime_secret_1: ${{ secrets.POSTGRES_PASSWORD }}
      runtime_secret_2: ${{ secrets.AUTH_SECRET }}
```

## Inputs

| Input | Obrigatório | Padrão | Uso |
|---|---:|---|---|
| `runner_label` | Sim | - | Label do runner self-hosted. |
| `service` | Sim | - | Serviço do `docker-compose.yml` a construir e atualizar. |
| `environment` | Sim | - | GitHub Environment aplicado ao job: `dev`, `hml` ou `prd`. |
| `compose_file` | Não | `docker-compose.yml` | Caminho do arquivo Compose relativo ao repositório. |
| `working_directory` | Não | `.` | Diretório de trabalho onde o Compose será executado. |
| `host_dirs` | Não | vazio | Diretórios absolutos do host, um por linha, que precisam existir. |
| `host_dirs_owner` | Não | `1000:1000` | UID:GID aplicado aos diretórios criados em `host_dirs`. |
| `push_to_registry` | Não | `true` | Publica a imagem no GHCR depois do build. |
| `runtime_dir` | Não | vazio | Diretório do host onde os arquivos de runtime serão gravados. |
| `runtime_files` | Não | vazio | Manifesto de secrets e variables que serão materializados no host. |
| `runtime_reject_value` | Não | vazio | Valor que deve ser rejeitado para secrets e variables obrigatórios. |

Os três inputs obrigatórios devem ser definidos em cada job. Os demais só precisam ser informados quando a aplicação usar a capacidade correspondente.

## Secrets e arquivos de runtime

O reusable declara doze slots opcionais, de `runtime_secret_1` a `runtime_secret_12`. O workflow consumidor mapeia cada slot para um secret do environment, e o manifesto referencia o slot:

```yaml
with:
  environment: prd
  runner_label: runner-prd
  service: minha-aplicacao-prd
  runtime_dir: /srv/prd/minha-aplicacao
  runtime_reject_value: PREENCHER
  runtime_files: |
    secret:runtime_secret_1:secrets-app/POSTGRES_PASSWORD:1000:1000
    secret:runtime_secret_1:secrets-db/postgres_password:70:70
    var:PUBLIC_URL:config-app/PUBLIC_URL:1000:1000
secrets:
  runtime_secret_1: ${{ secrets.POSTGRES_PASSWORD }}
```

Cada linha segue o formato `tipo:nome:caminho:uid:gid[:opcional]`. `tipo` é `secret` ou `var`; o caminho é relativo a `runtime_dir` e não pode atravessar diretórios com `..`. Arquivos são gravados com modo `600` e diretórios com modo `700`. Entradas marcadas como `opcional` são removidas quando o valor não existe.

Não registre valores de secrets em logs, argumentos de processo ou documentação. Para adicionar um novo secret, use o próximo slot explícito e atualize somente o workflow consumidor e a configuração do environment.

## Etapas do deploy

```mermaid
flowchart LR
    P[Push ou execução manual] --> E[GitHub Environment]
    E --> R[Runner self-hosted]
    R --> H[Prepara diretórios e runtime files]
    H --> T[Calcula tag ambiente.sha7]
    T --> B[Build com Docker Compose]
    B --> G[Publica no GHCR]
    G --> U[Atualiza o serviço com docker compose up]
    U --> C[Limpa imagens e versões antigas]
```

O reusable faz checkout, cria os diretórios solicitados, grava os arquivos de runtime, calcula a tag, constrói a imagem, publica no GHCR e atualiza somente o serviço indicado. Em `prd`, também publica a tag `latest`. A limpeza mantém cinco versões do pacote e remove imagens locais que não estão em uso.

Execuções do mesmo serviço compartilham o grupo de concorrência `deploy-<service>`: somente uma execução é processada por vez, e uma execução já iniciada não é cancelada por outra. O GitHub mantém apenas uma execução pendente por grupo; se uma nova execução for enfileirada, a pendente anterior pode ser substituída pela mais recente.

## Ambientes e promoção

O repositório consumidor deve criar e proteger os environments `dev`, `hml` e `prd`. Configure a aprovação de produção no próprio environment `prd` e mantenha os secrets e variables no environment correto.

O fluxo esperado é:

```text
feature -> dev -> hml -> main
```

Use pull requests para promover entre ambientes e para rollback por revert. Não faça merge direto nas branches protegidas. Mantenha serviços, portas, volumes e caminhos do host isolados entre ambientes.

## Requisitos do consumidor

- `docker-compose.yml` deve conter o serviço informado em `service`.
- O Dockerfile e o Compose precisam ser ajustados à aplicação; os exemplos do template não são uma aplicação funcional por si só.
- O nome da imagem no GHCR deve ser minúsculo, inclusive o nome da organização.
- O time usado em `CODEOWNERS` deve ser um time da organização com acesso de escrita ao repositório.
- O workflow deve declarar `contents: read` e `packages: write` quando publicar no GHCR.
- A configuração de aprovação de `prd` pertence ao repositório consumidor.

## Evolução

O workflow reutilizável é consumido com `@main`. Toda alteração deve passar por pull request, preservar os inputs existentes e considerar os consumidores atuais antes de mudar o comportamento. Mudanças incompatíveis exigem uma estratégia de migração coordenada, não apenas a alteração do template.
