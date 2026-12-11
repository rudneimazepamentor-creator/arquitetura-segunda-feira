# Arquitetura Segunda-feira — Assistente, WhatsApp, Pagamentos e Comissões

A arquitetura da operação automática que roda na DOMINA.IA, escrita para outro empresário **plugar na Segunda-feira
dele**: assistente de IA no WhatsApp, funil com vendedor, cobrança, Pix com toque do dono e comissões de parceiros.

**Documento completo:** [`docs/arquitetura-operacao.md`](docs/arquitetura-operacao.md)

> Só arquitetura: nenhum nome de cliente, aluno, vendedor ou parceiro, nenhum telefone, valor, chave, token ou
> endereço de servidor. Todo exemplo é fictício; os números (prazos, limites, tetos) são parâmetros nossos, para
> você trocar pelos seus.

## O que tem no documento

| Seção | Conteúdo |
|---|---|
| Princípios | IA escreve, regra ou humano autoriza; o dono decide pelo celular; uma fonte de verdade por assunto; todo processo nasce com fim combinado |
| Runtime | Servidor 24 h + computador de desenvolvimento; um `schedule.yaml` vira timers do systemd com alerta |
| WhatsApp + assistente | Evolution GO → ponte → bot (Postgres) → assistente; prompt, ritmo humano, voz, memória por contato, travas |
| Pagamentos | Cobrança em dois passos (prévia → confirmar), régua de cobrança, Pix com duas travas (toque do dono + validação de saque do gateway) |
| Funil e vendedor | Instagram, indicação, anúncio e evento → IA qualifica → ficha pronta para o vendedor; sistema de teste de 7 dias |
| Comissões | Cadastro de parceiros, regras de cálculo, ciclo mensal com validação do parceiro |
| Painel do dono | Telegram com cartões e botões, fila de notificações, Claude remoto |
| Travas e armadilhas | Erros reais de produção e a trava que impede cada um |
| Roteiro de implantação | 6 fases com critério para avançar |
| Perguntas de regra de negócio | Tabela "nosso padrão × sua resposta" |
| Prompt de partida | Texto para colar no seu Claude Code |

## Como usar

1. Copie `docs/arquitetura-operacao.md` para `docs/architecture/` do seu projeto.
2. Preencha a tabela de perguntas de regra de negócio com as suas respostas.
3. Cole o prompt da última seção no seu Claude Code e implante fase por fase.

Para criar sistemas para o seu negócio a partir do diagnóstico, veja também o repositório **metodo-criacao-de-sistemas**.
