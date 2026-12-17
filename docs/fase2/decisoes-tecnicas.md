# Decisões técnicas

Registar aqui as decisões que forem confirmadas durante a implementação. Este documento não altera retroativamente a fase 1.

| Decisão | Situação inicial |
|---|---|
| Framework: Laravel 12.x, PHP, MVC e Blade; base de dados MySQL 8.4 | Definido no relatório da fase 1 |
| API REST para regras de negócio e dados consumidos pela aplicação MVC | Previsto no relatório e exigido pelo enunciado |
| Dois projetos Laravel independentes no mesmo repositório | Proposto; confirmar com o grupo |
| Responsabilidades UC1/UC2 (Beatriz) e UC3/UC4 (Eduardo) | Definido no relatório |
| Responsabilidade e participação individual no UC5 | A confirmar com o professor; o enunciado prevê analytics para cada aluno |
| Estratégia de autenticação, sessões/tokens e comunicação entre Web e API | A decidir |
| Esquema, convenções de nomenclatura, regras de integridade e validações | Rever antes de criar migrations |
| Local de recolha de eventos e método de cálculo de duração das visitas | A decidir em conjunto |
| Política de dados de teste e demonstração | Proposta: utilizar exclusivamente dados fictícios |

## Registo de novas decisões

Para cada decisão, indicar a data, a questão, as alternativas consideradas, a decisão acordada e os documentos ou casos de uso afetados. Referenciar a issue e o pull request correspondentes.

Exemplos de aspetos a decidir: a atribuição de utilizadores a perfis e âmbito académico, o formato dos erros da API, as regras de concorrência na gravação e o encerramento transacional da semana. A base de dados e o código devem respeitar a especificação final ou documentar explicitamente eventuais ajustes.
