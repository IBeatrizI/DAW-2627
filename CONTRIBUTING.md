# Colaboração e fluxo de trabalho

## Branches

- `main`: versão estável e integrada.
- `chore/prepare-phase2`: reorganização inicial da documentação e preparação da implementação.
- `chore/setup-laravel`: configuração inicial, revista por ambos.
- `feature/uc1-pautas` e `feature/uc2-presencas`: Beatriz.
- `feature/uc3-encerramento`, `feature/uc4-assiduidade`: Eduardo.
- `feature/uc5-analytics`: a definir.
- `fix/<descricao>`: correção específica.

Não é necessário criar todas as branches antecipadamente. Criar uma branch quando se começa a tarefa, com base na versão atual de `main`. Nas alterações partilhadas, combinar primeiro as tabelas, os contratos da API e as dependências; associar cada contribuição à sua issue.

## Rotina de trabalho

```bash
git switch main
git pull --ff-only origin main
git switch -c feature/uc1-pautas
# Implementar e testar apenas a tarefa em causa
git status
git add <ficheiros>
git commit -m "feat(uc1): create attendance sheet"
git push -u origin feature/uc1-pautas
```

Depois, abrir um pull request para `main`, indicar os testes realizados e pedir ao colega que reveja as alterações. Antes de continuar noutra tarefa, sincronizar novamente com `main`. Não fazer push forçado nem misturar alterações não relacionadas no mesmo commit.

### Mensagens de commit

| Prefixo | Uso | Exemplo |
|---|---|---|
| `feat` | Nova funcionalidade | `feat(uc2): save attendance records` |
| `fix` | Correção | `fix(uc1): prevent classroom conflicts` |
| `docs` | Documentação | `docs: document API endpoints` |
| `test` | Testes | `test(uc3): reject incomplete weeks` |
| `chore` | Preparação/configuração | `chore: configure Laravel projects` |

## Regras

- Manter o `composer.lock` e, quando existir, o `package-lock.json` no Git.
- Nunca publicar ficheiros `.env`, credenciais, tokens, dados académicos reais ou exportações da base de dados com informação pessoal.
- Usar seeders e dados fictícios para desenvolvimento e demonstração.
- Registar novas decisões e divergências da fase 1 em [decisões técnicas](docs/fase2/decisoes-tecnicas.md).
- Testar o fluxo normal, alternativas, erros e autorização por perfil antes do merge.
- Evitar alterações diretas aos ficheiros históricos da fase 1; documentar eventuais alterações de implementação na fase 2.

## Issues

Abrir uma issue por tarefa com responsável, UC relacionado, critérios de aceitação e dependências. Usar as tarefas do [plano de implementação](docs/fase2/plano-implementacao.md) como ponto de partida. Na revisão, confirmar o código desenvolvido individualmente, relevante para a defesa da fase 2.
