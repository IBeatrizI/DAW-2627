# DAW 2026/2027 — Gestão de Presenças em Contexto Letivo

**Licenciatura em Engenharia Informática · Desenvolvimento de Aplicações Web · IPBeja**

**Autores:** Beatriz Caixeiro (21198) e Eduardo Madeira (26889)

**Estado:** Fase 1 concluída; Fase 2 em preparação.

## Sobre o projeto

O sistema pretende apoiar a gestão das pautas e do registo de presenças nas aulas, o encerramento semanal, a consulta de indicadores de assiduidade e a análise da utilização da plataforma. O acesso às funcionalidades depende do perfil e do âmbito de atuação de cada utilizador.

## Casos de uso

| UC | Funcionalidade | Atores | Responsabilidade prevista no relatório |
|---|---|---|---|
| UC1 | Criar pautas e planear aulas | Docente | Beatriz |
| UC2 | Registar presenças | Docente | Beatriz |
| UC3 | Encerrar semanas e consultar o histórico | Docente | Eduardo |
| UC4 | Consultar e analisar a assiduidade | Docente, técnico e dirigente | Eduardo |
| UC5 | Analisar a utilização do sistema | Técnico do Gabinete de Qualidade | Eduardo; a confirmar  |

Os UC1–UC4 relacionam-se pela sequência de dados: pauta → aulas → presenças → encerramento → indicadores. O UC5 utiliza os registos de atividade da plataforma.

## Documentação

### Fase 1 — Análise e desenho

- [Índice da documentação e dos recursos](docs/fase1/README.md)
- [Atores e requisitos](docs/fase1/01-atores-requisitos.md)
- [Casos de uso](docs/fase1/02-casos-de-uso.md)
- [Modelo de dados](docs/fase1/03-base-de-dados.md)
- [Storyboards e wireframes](docs/fase1/04-prototipos.md)
- [Perfis e permissões](docs/fase1/05-perfis-permissoes.md)

[![Diagrama dos casos de uso](docs/fase1/diagrams/casos-de-uso.png)](docs/fase1/diagrams/casos-de-uso.png)

### Fase 2 — Implementação

- [Arquitetura e organização previstas](docs/fase2/README.md)
- [Plano de implementação e critérios de aceitação](docs/fase2/plano-implementacao.md)
- [Decisões técnicas a validar](docs/fase2/decisoes-tecnicas.md)
- [Fluxo de trabalho Git](CONTRIBUTING.md)

## Estrutura do repositório

```text
DAW-2627/
├── README.md
├── CONTRIBUTING.md
├── .gitignore
├── docs/
│   ├── fase1/
│   │   ├── 01-atores-requisitos.md
│   │   ├── 02-casos-de-uso.md
│   │   ├── 03-base-de-dados.md
│   │   ├── 04-prototipos.md
│   │   ├── 05-perfis-permissoes.md
│   │   ├── diagrams/
│   │   ├── prototypes/
│   │   │   ├── storyboards/
│   │   │   └── wireframes/uc1…uc5/
│   │   └── report/
│   └── fase2/
│       ├── README.md
│       ├── plano-implementacao.md
│       └── decisoes-tecnicas.md
└── gestao-presencas/
    ├── README.md
    ├── api/              # a criar na implementação
    └── web/              # a criar na implementação
```

A fase 1 mantém os seus artefactos de referência; o código das aplicações ficará separado da documentação. A reorganização não altera o modelo de dados nem as regras de negócio da fase 1. O estado anterior pode ser consultado no [commit final da documentação](https://github.com/IBeatrizI/DAW-2627/tree/823dfe025b926e5c809c56d062c92ed991ea8524).

## Tecnologias previstas

- **API REST:** PHP e Laravel 12.x, com regras de negócio e acesso à base de dados.
- **Aplicação web:** Laravel 12.x, MVC e Blade, consumindo a API.
- **Base de dados:** MySQL 8.4.
- **Prototipagem:** Figma e Excalidraw.
- **Versionamento:** Git e GitHub.

Ainda não existe uma aplicação funcional neste repositório. As instruções de instalação, configuração e execução serão acrescentadas após a inicialização dos projetos.
