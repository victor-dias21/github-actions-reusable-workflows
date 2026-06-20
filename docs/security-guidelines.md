# Guia de Seguranca

## Principios

- Comece com `permissions: contents: read`.
- Eleve permissoes apenas nos jobs que precisam.
- Use OIDC para AWS, Azure ou GCP sempre que possivel.
- Use environments protegidos para deploy e apply.
- Prefira secrets explicitamente passados ao reusable workflow.
- Evite expor `terraform plan` quando o plano puder conter dados sensiveis.

## Pinning de actions

Este catalogo fixa actions em versoes principais/estaveis para legibilidade de laboratorio e portabilidade. Em uso produtivo sensivel, substitua tags como `@v4` por SHAs completos revisados, conforme recomendacao oficial do GitHub para imutabilidade maxima.

## Pull requests externos

- Nao use secrets em workflows acionados por forks nao confiaveis.
- Evite `pull_request_target` salvo quando houver desenho de seguranca especifico.
- Nunca execute scripts do PR com token elevado.

## AWS OIDC

Workflows AWS usam `id-token: write` somente nos jobs que assumem role. A role AWS deve restringir `sub` e `aud` conforme repositorio, branch, tag ou environment esperado.
