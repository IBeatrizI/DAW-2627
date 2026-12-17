# Fase 2 — Implementação

Objetivo: desenvolver o protótipo funcional com base nos cinco casos de uso, modelos de dados e interfaces definidos na [fase 1](../fase1/README.md).

A implementação usará Laravel 12.x, PHP, MVC/Blade e MySQL 8.4, articulando a aplicação MVC com uma API REST.

## Arquitetura proposta

Para tornar a separação de responsabilidades visível e facilitar a integração, propõe-se colocar **dois projetos Laravel no mesmo repositório**.

```mermaid
flowchart LR
    U[Utilizador] --> W[Aplicação MVC / Blade]
    W -->|Pedidos HTTP / JSON| A[API REST]
    A -->|Eloquent / SQL| D[(MySQL)]
```

- **API — `gestao-presencas/api/`:** acesso à base de dados, modelos, migrations, seeders, regras de negócio, validações e endpoints REST. As operações protegidas validam as permissões no servidor.
- **Web — `gestao-presencas/web/`:** controladores MVC, vistas Blade, navegação e interação com o utilizador; obtém os dados de negócio através da API, sem duplicar o acesso às tabelas do domínio.
- **Base de dados:** esquema único do domínio, gerido através das migrations da API.
- **Autenticação e analytics:** definir em conjunto onde ficam os mecanismos de autenticação e recolha da atividade. O enunciado permite que estes mecanismos sejam incorporados na aplicação MVC ou disponibilizados via API.

As duas pastas serão criadas durante a inicialização dos projetos; não há ainda código, migrations ou endpoints implementados. A divisão física em dois projetos é uma proposta organizacional, não uma decisão exigida explicitamente pelo enunciado.

## Responsabilidades previstas

| Área | Beatriz | Eduardo |
|---|---|---|
| Preparação da base comum | Em conjunto | Em conjunto |
| UC1 — Criação da pauta e planeamento | Responsável | |
| UC2 — Registo de presenças | Responsável | |
| UC3 — Encerramento e histórico | | Responsável |
| UC4 — Indicadores de assiduidade | | Responsável |
| UC5 — Analytics | A confirmar | Responsável previsto no relatório |


## Próximos passos

1. Confirmar a arquitetura, a divisão do UC5 e as tecnologias.
2. Inicializar os projetos Laravel e configurar o ambiente de desenvolvimento.
3. Definir migrations, modelos e dados fictícios, a partir do modelo relacional validado.
4. Implementar autenticação, autorização e layout comum.
5. Definir o contrato de endpoints e desenvolver os cinco UC.
6. Integrar, testar, documentar e preparar a demonstração individual.

Consultar o [plano detalhado](plano-implementacao.md), as [decisões a validar](decisoes-tecnicas.md) e o [fluxo Git](../../CONTRIBUTING.md).
