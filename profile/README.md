# AURA-ENG-DEVOPS

Padrões compartilhados de engenharia e automação para os repositórios da Aura Minerals.

## O que mantemos

- Workflow reutilizável para build e deploy de aplicações com Docker Compose.
- Template de workflow para iniciar rapidamente um pipeline de aplicação.
- [`repo-app-template`](https://github.com/AURA-ENG-DEVOPS/repo-app-template), com estrutura de aplicação, documentação e exemplos de configuração.

## Fluxo de entrega

As aplicações promovem mudanças por pull request no fluxo:

```text
dev -> hml -> main
```

Cada repositório configura seus próprios environments, secrets, variables, `CODEOWNERS` e parâmetros de serviço.

Consulte o [repositório de workflows compartilhados](https://github.com/AURA-ENG-DEVOPS/.github) para conhecer a arquitetura e os padrões disponíveis.
