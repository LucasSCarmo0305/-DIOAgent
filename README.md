# DIO Agent — Mentor de Cibersegurança

Evolução educacional do **DIO Agent** para atuar como mentor de cibersegurança, avaliando contexto, impacto, probabilidade, severidade e caminhos de correção defensiva em laboratório.

## Especialização e Motivação
Em vez de responder diretamente com comandos ou trechos genéricos, o agente foi especializado para conduzir uma análise estruturada de segurança — avaliando contexto, risco e mitigação — e apoiar o aprendizado prático em laboratório.

## Arquivos Criados e Alterados
- `skills/vulnerability-analysis/SKILL.md`: roteiro de execução da skill seguido pelo agente.
- `skills/vulnerability-analysis/README.md`: documentação da skill para leitura humana.
- `agent/knowledge/security-basics.md`: base conceitual (vulnerabilidade, ameaça, risco, tríade CID e boas práticas).
- `agent/persona.md`: reforço da postura de mentor de segurança e priorização de contexto/defesa.
- `AGENTS.md`: registro da skill `vulnerability-analysis` na tabela de habilidades.
- `app.py`: script de laboratório usado para testar entrada vulnerável e correção com consulta parametrizada.

## Como Rodar no Hermes
1. Abra o terminal na pasta raiz do repositório clonado.
2. Inicie o `hermes` a partir dessa pasta raiz para que ele encontre `AGENTS.md`, `agent/` e `skills/`.
3. Teste com o `app.py` ou descreva um cenário de laboratório (ex.: servidor Ubuntu exposto).

## Melhoria Escolhida
Padronização da saída com **Impacto**, **Probabilidade** e **Severidade** vinculadas à tríade CID e exigência de perguntas de contexto antes de sugerir comandos operacionais.

## Evidências de Teste
- *(Adicione aqui os prints da análise do `app.py` vulnerável vs. corrigido e da conversa sobre o cenário exposto no Hermes.)*