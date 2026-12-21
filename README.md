# ChainGuard Ledger — Arquitetura de Rastreabilidade Encadeada

> Proposta de camada lógica de integridade transacional baseada em continuidade de estado, descarte de dados temporários e bloqueio silencioso (`ERRO 702`).
> *Em palavras simples: não basta anotar o que saiu de uma conta e foi para outra. O sistema precisa provar **quem é** e **quem pode** dar aquele passo agora, apagar o temporário em seguida e travar sem dar pistas.*

## 1. O problema
Em muitas operações digitais, o titular é validado na entrada, mas os movimentos seguintes são avaliados de forma isolada. Isso abre espaço para:

- **Repetição (replay) e manipulação de sequência:** tentar usar de novo um código que já funcionou.
- **Rastrear o ativo sem governar quem autoriza:** acompanhar o caminho do saldo sem amarrar quem pode mexer nele naquele momento.
- **Erros detalhados demais:** dizer o que falhou entrega um mapa ao invasor.

## 2. A solução proposta
Uma camada complementar sobre as credenciais que a instituição já possui:

1. **Estado encadeado:** cada operação se liga ao último registro confirmado. *Se pular um elo, a corrente trava.*
2. **Ciclo efêmero (criar → confirmar → apagar):** o dado temporário cumpre o papel e é descartado.
3. **Bloqueio silencioso:** resposta genérica para fora, motivo real só na auditoria interna.
4. **Recuperação sem perda de histórico (planejada):** revalidar o titular e emitir nova autorização mantendo o livro anterior.

## 3. Como testar
Abra o `index.html` em um navegador atualizado.

1. Clique em **Criar desafio**.
2. Clique em **Confirmar e apagar** e veja o novo elo no livro.
3. Clique em **Testar replay** e **Testar adulteração** para ver o `ERRO 702`.

Na demo, a auditoria interna aparece na tela só para fins de explicação.

## 4. Escopo e limitações
Prova de conceito que roda apenas no navegador. *É o começo da conversa, não um sistema bancário.*

- Não há assinaturas, chaves nem autenticação de identidade
- A cadeia é única e não controla saldos
- Quem controla a página pode recalcular a cadeia
- Não usar com valores ou dados reais

## 5. Próximos passos
- Assinar transações e autenticar o titular
- Validar em um servidor
- Implementar revogação e recuperação
- Escrever o modelo de ameaça
