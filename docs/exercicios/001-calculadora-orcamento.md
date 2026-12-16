# Exercício 001 — Calculadora de Orçamento

**Data:** 15/12/2026
**Status:** concluído
**Fase do plano:** Fase 0 — Preparação / Semana 1

## Enunciado

Recebo um salário, tenho contas fixas todo mês e quero saber quanto sobra —
e se sobra. Escrever o algoritmo antes de codar.

## Parte A — Análise

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Informações de entrada | Salário e valores das contas |
| 2 | São texto | Nenhuma nesta versão (nome de conta só seria usado para categorizar, o que fica para a v1) |
| 3 | Números inteiros | A **quantidade de contas** — é ela que gera a repetição da leitura |
| 4 | Casas decimais | Salário e valores das contas |
| 5 | Operação | Soma dos valores das contas e subtração do salário |

### Decisão de escopo

Nesta versão o programa **não** pede o nome das contas. Pedir um dado que
não é usado é defeito de projeto: confunde o usuário e cria trabalho inútil.
Nome de conta passa a fazer sentido na v1, quando existe categorização.

## Parte B — Algoritmo (primeira versão)

```text
INÍCIO
1. Receber salário
2. Receber contas do mês
3. Subtrair salário pelas contas
4. Informar resultado
5. Se positivo, informar "Sobrou X"
6. Se negativo, informar "Faltou X"
FIM
```

## Parte B — Algoritmo corrigido

```text
INÍCIO
1.  Escrever "Digite seu salário:"
2.  Ler salario                      (decimal)
3.  Escrever "Quantas contas você tem?"
4.  Ler quantidade                   (inteiro)
5.  totalContas ← 0
6.  Repetir quantidade vezes:
    6.1  Escrever "Valor da conta:"
    6.2  Ler valorConta              (decimal)
    6.3  totalContas ← totalContas + valorConta
7.  sobra ← salario − totalContas
8.  Se sobra ≥ 0:
    8.1  Escrever "Sobrou R$ " + sobra
9.  Senão:
    9.1  Escrever "Faltou R$ " + (totalContas − salario)
FIM
```

### O que mudou e por quê

| Correção | Motivo |
|---|---|
| Acumulador `totalContas ← 0` antes da repetição | Sem somar as contas, não existe valor único para subtrair |
| Repetição controlada por `quantidade` | Permite N contas sem escrever um passo para cada uma |
| Caso negativo exibe `totalContas − salario` | A sobra negativa imprimiria "Faltou -450,00", que não significa nada |
| Quantidade tipada como inteiro | É o contador da repetição |

## Parte C — Teste de mesa

### Cenário 1 — sobra positiva

Entradas: salário 2500,00 · aluguel 1200,00 · luz 180,50 · internet 99,90

| Passo | salario | quantidade | totalContas | sobra |
|---|---|---|---|---|
| 2 | 2500,00 | — | — | — |
| 4 | 2500,00 | 4 | — | — |
| 5 | 2500,00 | 4 | 0,00 | — |
| 6 (4x) | 2500,00 | 4 | 1680,40 | — |
| 7 | 2500,00 | 4 | 1680,40 | **1019,60** |
| 8.1 | — | — | — | `Sobrou R$ 1019,60` |

Conferência manual: 2500 − 1200 − 180,50 − 99,90 = **1019,60** ✅

### Cenário 2 — sobra negativa

Entradas: salário 1500,00 · mesmas contas (total 1680,40)

| Passo | salario | totalContas | sobra | Saída |
|---|---|---|---|---|
| 7 | 1500,00 | 1680,40 | **−180,40** | — |
| 9.1 | — | — | — | `Faltou R$ 180,40` |

Saída esperada sem sinal negativo ✅

### Cenário 3 — sobra exatamente zero (caso de borda)

Entradas: salário 1680,40 · mesmas contas (total 1680,40)

| Passo | salario | totalContas | sobra | Saída |
|---|---|---|---|---|
| 7 | 1680,40 | 1680,40 | **0,00** | — |
| 8.1 | — | — | — | `Sobrou R$ 0,00` |

Decisão: a condição é `sobra ≥ 0`, então zero cai no ramo positivo. Poderia
ser um terceiro ramo (`Sobrou exatamente o suficiente`), mas isso é escolha
de produto, não de lógica. Registrado aqui para não ser esquecido.

## Aprendizados

- **Acumulador:** variável que começa em zero e recebe valores dentro de uma
  repetição. Aparece em praticamente todo programa de controle financeiro.
- **Contador como entrada:** a quantidade de itens não é só um número — é o
  que controla quantas vezes o bloco se repete.
- **Dinheiro nunca é `double` nem `int`.** `double` perde centavo por
  arredondamento binário; `int` não representa centavos. A partir do v0 do
  Fluxo será `BigDecimal`.
- **Tratar o caminho negativo é parte do exercício, não extra.** Um programa
  que só funciona no cenário feliz não está pronto.
- **Ler dado que não se usa é defeito de projeto.** Se o nome da conta entra,
  ele precisa servir para algo.

## Próximos passos

- [ ] Converter este algoritmo em Java (semana 2), usando `BigDecimal` e `Scanner`
- [ ] Repetir o exercício substituindo a quantidade informada por uma condição
  de parada (ex.: digitar 0 para encerrar) — introduz `while`
- [ ] Levar as duas versões para o Fluxo v0, que fará o mesmo cálculo com
  persistência em PostgreSQL