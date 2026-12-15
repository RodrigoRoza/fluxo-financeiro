# Fluxo Financeiro

API de controle financeiro pessoal — lançamentos diários, gastos de cartão de
crédito, contas e gastos fixos mensais, valores a receber e acompanhamento de
investimentos (ações e FIIs).

> **Status:** em desenvolvimento. Este repositório faz parte da minha transição
> de carreira para desenvolvimento Back-end Java e evolui junto com os estudos.
> Cada versão está descrita abaixo.

## Objetivo

Substituir planilhas soltas por uma aplicação única que responda, em qualquer
momento: quanto eu gastei por categoria neste mês, quanto vai vencer nos próximos
30 dias, quanto tenho a receber, e como está a rentabilidade dos meus ativos.

## Versões planejadas

| Versão | Escopo | Stack |
|--------|--------|-------|
| **v0** | CRUD de lançamentos em console, saldo do período, persistência em PostgreSQL via JDBC | Java, JDBC, PostgreSQL |
| **v1** | API REST: lançamentos, contas, cartões, gastos fixos, valores a receber, cálculo de fatura | Java, Spring Boot, Spring Data JPA, PostgreSQL, Docker |
| **v2** | Login, isolamento de dados por usuário, orçamento por categoria, testes, CI | Spring Security, JWT, OpenAPI, JUnit, Mockito, Testcontainers, GitHub Actions |
| **v3** | Serviço de cotações com cache, eventos, fechamento mensal em lote, agente de IA para categorização | Microsserviços, RabbitMQ, Kafka, Redis, Spring Batch, Micrometer, LangChain4j |

## Decisões técnicas

- **`BigDecimal` em todos os valores monetários.** `double` perde centavo em
  arredondamento e é inaceitável em domínio financeiro.
- **Competência separada de caixa.** Todo lançamento guarda data de competência
  (quando o gasto ocorreu) e data de pagamento (quando o dinheiro saiu). Saldo usa
  caixa; relatório por categoria usa competência.
- **Compra no cartão é obrigação, não despesa.** Modelada como compra → parcelas →
  fatura, com ciclo de fechamento e vencimento.
- **Monólito primeiro.** A divisão em serviços só acontece na v3, quando houver
  motivo técnico real — o serviço de cotações tem tráfego externo e cache próprios.

## Como rodar

_A ser preenchido quando a primeira versão executável existir (v0)._

## Autor

Rodrigo Roza — [LinkedIn](https://www.linkedin.com/in/rodrigoroza0/) · [GitHub](https://github.com/RodrigoRoza)
