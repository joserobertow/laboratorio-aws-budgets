# Laboratório AWS Budgets — Orçamento e Alertas de Custos

Projeto de aprendizado prático realizado como **atividade da Escola da Nuvem**, com foco em controle de custos na AWS usando o serviço **AWS Budgets**.

> Este repositório documenta minha prática de estudo. Antes de publicar prints, revise se não há informações sensíveis que você não queira expor (e-mail, ID de conta, etc.).

## Objetivos

- Acessar o serviço **AWS Budgets** pelo Console de Gerenciamento da AWS.
- Criar um orçamento com limite personalizado.
- Configurar alertas por e-mail baseados em percentuais de uso.
- Validar a criação do orçamento e testar/entender notificações automáticas.

## Cenário

Simulação de um estudante/desenvolvedor iniciante usando a AWS para aprender e realizar testes. Para evitar surpresas na fatura, foi configurado um orçamento simples com:

- **Limite:** US$ 10,00
- **Alerta:** notificação por e-mail quando **10%** do valor orçado for atingido (gatilho real/Actual)

## Arquitetura / referência visual

![Arquitetura do laboratório AWS Budgets](images/arquitetura.jpg)

## Passo a passo (resumo da prática)

1. Acessar o **Console de Gerenciamento da AWS** e abrir o serviço **AWS Budgets**.
2. Clicar em **Criar orçamento** e selecionar **Personalizar (Avançado)**.
3. Definir o nome do orçamento (ex.: `meu-budget-<nome>`).
4. Em **Definir o valor do orçamento**, informar **US$ 10** como valor orçado.
5. Adicionar um **limite de alerta**:
   - **Limite:** `10`
   - **Tipo:** `% do valor orçado`
   - **Acionador:** `Real` (Actual)
   - **Destinatário:** e-mail para receber notificações
6. Revisar e criar o orçamento.
7. Validar na lista de orçamentos: nome, valor orçado, valor usado e alertas configurados.

## Evidência

![Alerta/Budget configurado](images/alerta1.png)

![Budget configurado no gerenciamento da AWS](images/budget-gerenciamento.jpg)

## Por que AWS Budgets é importante?

Configurar um budget é uma prática fundamental de **gestão de custos na nuvem**. Ele ajuda a:

- **Dar visibilidade** sobre gastos em andamento.
- **Alertar proativamente** antes que o custo ultrapasse o limite desejado.
- **Permitir ação rápida**: investigar origem, desligar recursos não usados, otimizar serviços.
- **Evitar surpresas** na fatura ao final do ciclo.

## Boas práticas

- Definir orçamentos desde o início de estudos/testes na AWS.
- Usar alertas em múltiplos limiares (ex.: 10%, 50%, 80%, 100%).
- Revisar regularmente os destinatários de e-mail.
- Encerrar/excluir recursos de laboratório para evitar cobranças inesperadas.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    ├── alerta1.png
    └── arquitetura.jpg
```

## Créditos

Atividade prática realizada como parte do meu aprendizado na **Escola da Nuvem**. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras.

---

**Data da atividade:** 01 de outubro de 2026.
