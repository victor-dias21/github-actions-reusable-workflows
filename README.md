# github-actions-reusable-workflows

Catalogo de workflows reutilizaveis para GitHub Actions com foco em DevOps, SRE, CI/CD, seguranca e infraestrutura como codigo.

## Objetivo

Centralizar workflows padronizados para reduzir duplicacao entre repositorios e facilitar a adocao de boas praticas como:

- `workflow_call` para reutilizacao;
- permissoes minimas por workflow;
- `concurrency` para evitar execucoes concorrentes perigosas;
- cache de dependencias;
- AWS OIDC sem access keys long-lived;
- validacoes de Terraform, Docker, linguagens e seguranca;
- exemplos prontos de consumo.

## Workflows Disponiveis

| Workflow | Uso |
| --- | --- |
| `reusable-terraform-ci.yml` | `fmt`, `init`, `validate` e opcional `plan` sem publicar artefato sensivel |
| `reusable-terraform-plan-aws.yml` | Terraform plan com AWS OIDC e upload do plano como artefato |
| `reusable-terraform-apply-aws.yml` | Terraform apply com AWS OIDC, ambiente protegido e concurrency |
| `reusable-docker-build-push.yml` | Build Docker, metadata, cache e push opcional para registry |
| `reusable-python-ci.yml` | Instala dependencias, lint opcional, typecheck opcional e testes |
| `reusable-node-ci.yml` | npm/yarn/pnpm, lint opcional, build opcional e testes |
| `reusable-go-ci.yml` | Go fmt, vet e test |
| `reusable-java-maven-ci.yml` | Maven test/package com cache |
| `reusable-security-scan.yml` | Dependency Review, CodeQL e Trivy filesystem |
| `reusable-release-github.yml` | Criacao de GitHub Release com `gh` |
| `reusable-docs-check.yml` | Validacao simples de Markdown e links locais |
| `catalog-ci.yml` | Validacao do proprio catalogo em `push` e `pull_request` |

## Como Usar

Exemplo chamando o workflow Python:

```yaml
name: Python

on:
  pull_request:
  push:
    branches:
      - main

jobs:
  ci:
    uses: victor-dias21/github-actions-reusable-workflows/.github/workflows/reusable-python-ci.yml@main
    with:
      python-version: "3.12"
      install-command: "python -m pip install -r requirements-dev.txt"
      lint-command: "ruff check ."
      test-command: "pytest"
```

Veja mais exemplos em [`examples/`](examples/).

## Boas Praticas Aplicadas

- Use `permissions` explicitas e minimamente necessarias.
- Prefira OIDC para cloud ao inves de secrets permanentes.
- Use `environment` em applies/deploys para exigir aprovacao quando necessario.
- Evite `pull_request_target` para codigo nao confiavel.
- Fixe versoes das actions e considere pinning por SHA completo em ambientes criticos.
- Separe `plan` de `apply` e use `concurrency` em operacoes de escrita.
- Nao publique planos Terraform contendo secrets em repositorios sem controle adequado.

## Status

Catalogo inicial pronto para uso e evolucao.
