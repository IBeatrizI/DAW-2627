# Plano de implementação

Este plano é uma proposta de organização de tarefas. Cada item pode originar uma issue no GitHub. Não representa funcionalidades concluídas.

## 1. Fundação comum

- [ ] Confirmar organização API/MVC, responsabilidades e ambiente compatível com Laravel 12.x e MySQL 8.4.
- [ ] Inicializar os projetos e versionar as configurações de exemplo, sem credenciais.
- [ ] Rever o modelo de dados com o relatório (chaves, cardinalidades, unicidade, restrições e perfis).
- [ ] Criar migrations e seeders com dados académicos fictícios: escolas, cursos, UC, turmas, docentes, salas, anos letivos, alunos e inscrições.
- [ ] Definir autenticação e autorização por perfil e âmbito; implementar layout base e navegação de cada perfil.
- [ ] Acordar contratos da API (rotas, parâmetros, respostas, erros e autenticação).

## 2. Implementação dos casos de uso

| Tarefa | Responsabilidade prevista | Dependências |
|---|---|---|
| UC1 — Criar pauta e planear aulas | Beatriz | Modelo de dados, autenticação e autorizações |
| UC2 — Registar presenças | Beatriz | UC1, aulas e alunos inscritos |
| UC3 — Encerrar semana e consultar histórico | Eduardo | UC1 e UC2; regras de fecho e snapshot |
| UC4 — Consultar indicadores | Eduardo | Registos de assiduidade e histórico; autorização |
| UC5 — Analisar atividade | A confirmar  | Recolha de atividade e autorização |

### Critérios mínimos de aceitação

Estes critérios resumem os fluxos da fase 1; a especificação completa permanece em [02 — Casos de uso](../fase1/02-casos-de-uso.md).

**UC1**
- [ ] Criar a pauta para uma turma autorizada, sem duplicados, com 15 semanas inicialmente vazias.
- [ ] Permitir planear aulas por semana e validar datas, horários, sala e conflitos conforme os requisitos.
- [ ] Mostrar conflitos no próprio modal, mantendo os valores inseridos.

**UC2**
- [ ] Listar os alunos inscritos na turma e permitir registar presente, ausente e falta justificada.
- [ ] Guardar alterações em semanas abertas, distinguindo presenças ainda por preencher.
- [ ] Impedir a eliminação de uma aula com presenças registadas e rejeitar edições indevidas.

**UC3**
- [ ] Bloquear o encerramento quando a semana não cumpra os requisitos de aulas e presenças completas.
- [ ] Calcular o resumo, exigir confirmação por palavra-passe e tornar o encerramento irreversível.
- [ ] Manter o histórico e impedir alterações após o fecho, incluindo tentativas de alteração pela API.

**UC4**
- [ ] Aplicar filtros e consultar os indicadores correspondentes ao âmbito autorizado do utilizador.
- [ ] Validar os resultados numéricos e gráficos face aos dados de teste.
- [ ] Testar restrições dos vários perfis e o comportamento sem dados.

**UC5**
- [ ] Recolher os eventos de atividade necessários para os indicadores definidos.
- [ ] Filtrar por período e apresentar visitas/páginas mais visitadas, utilizadores ativos, duração média e funcionalidades mais utilizadas, conforme a especificação.
- [ ] Testar a consulta sem registos e o controlo de acesso do técnico.

## 3. Integração e testes

- [ ] Executar migrations e seeders num ambiente de teste com dados fictícios.
- [ ] Verificar o percurso completo UC1 → UC2 → UC3 → UC4.
- [ ] Testar os endpoints REST, as vistas MVC e os erros de validação.
- [ ] Testar acessos indevidos, alterações concorrentes relevantes e transações das operações críticas.
- [ ] Verificar o comportamento em desktop, tablet e smartphone.
- [ ] Documentar instalação, configuração, execução e contas de demonstração fictícias.
- [ ] Preparar o relatório de implementação e a defesa individual, incluindo as decisões técnicas e o código de cada autor.

## Sugestão de organização das issues

Começar com as issues **Preparação do ambiente**, **Modelo de dados e seeds**, **Autenticação/perfis**, **Layout comum**, **UC1**, **UC2**, **UC3**, **UC4**, **UC5** e **Integração/testes**. Subdividir apenas quando a tarefa for demasiado grande, referenciando a issue principal. Os estados podem ser simples: A fazer → Em curso → Em revisão → Concluído.
