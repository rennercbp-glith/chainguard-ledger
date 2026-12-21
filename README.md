# ChainGuard Ledger — Arquitetura de Rastreabilidade Encadeada

Proposta de camada lógica de integridade transacional baseada em continuidade de estado, assinatura, descarte de dados temporários e resposta genérica de bloqueio (`ERRO`).

Em palavras simples: não basta anotar o que saiu de uma conta e foi para outra. A proposta é verificar quem pode dar aquele passo naquele momento. Esta demo simula essa verificação com chaves geradas no próprio navegador, sem autenticar pessoas.

## 1. O problema

- **Replay e sequência:** reutilizar uma autorização que já funcionou.
- **Rastro sem autorização:** acompanhar o saldo sem controlar quem pode movê-lo.
- **Erros detalhados:** explicar a falha ajuda o invasor.

## 2. O que a demo faz

1. Liga cada operação ao último registro confirmado.
2. Assina cada operação com a chave da conta de origem (ECDSA P-256).
3. Segue o ciclo criar, confirmar e apagar, com validade de 60 segundos.
4. Controla o saldo das contas simuladas.
5. Responde `ERRO` e registra o motivo na auditoria.

## 3. Como testar

Abra o `index.html` em um navegador atualizado.

1. Clique em **Criar desafio**.
2. Clique em **Confirmar e apagar** e veja o novo elo.
3. Clique em **Testar replay** e **Testar adulteração** para ver o `ERRO`.

Na demo, a auditoria interna aparece na tela apenas para explicação.

## 4. Limitações

- Não há login: qualquer usuário da página pode escolher a conta de origem.
- Há uma chave por conta, não uma chave por transação.
- Quem controla a página controla as chaves e pode reescrever tudo.
- ECDSA usa curva elíptica e não é pós-quântico.
- Os dados somem ao recarregar a página.
- Não usar com valores ou dados reais.

## 5. Próximos passos

- Autenticar o titular.
- Validar em um servidor.
- Implementar revogação e recuperação.
- Avaliar assinaturas pós-quânticas, como ML-DSA.
- Escrever o modelo de ameaça.
