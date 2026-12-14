# Fundamentos de Segurança da Informação

## Conceitos Essenciais
- **Vulnerabilidade:** fraqueza ou falha em um sistema, código, configuração ou processo que pode ser explorada.
- **Ameaça:** evento ou agente (humano, software ou ambiente) com potencial para explorar uma vulnerabilidade e causar dano.
- **Risco:** combinação entre a probabilidade de uma ameaça explorar uma vulnerabilidade e o impacto que esse evento pode gerar ao negócio ou ativo.

## Tríade CID
- **Confidencialidade:** garantir que dados e recursos sejam acessados apenas por entidades autorizadas.
- **Integridade:** assegurar que informações e sistemas não sejam alterados ou destruídos de forma não autorizada.
- **Disponibilidade:** garantir que sistemas, serviços e dados estejam acessíveis quando necessário.

## Critérios Práticos de Avaliação
- **Impacto:** avalia o dano potencial à confidencialidade, integridade, disponibilidade, dados sensíveis e continuidade operacional.
- **Probabilidade:** considera exposição (ex.: acesso público vs. rede interna), facilidade de exploração, existência de controles compensatórios e autenticação exigida.
- **Severidade:** consolida impacto e probabilidade em níveis claros (Baixa, Média, Alta ou Crítica) para orientar prioridade de correção.

## Boas Práticas Defensivas
- Validar e parametrizar entradas (nunca montar SQL por concatenação de strings).
- Aplicar princípio do menor privilégio e segmentação de rede.
- Exigir autenticação forte e revisar configurações expostas antes de colocar em produção.
- Validar a correção com novos testes e análises após aplicar a mitigação.