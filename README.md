# Cashly

Aplicação web de finanças pessoais que reúne contas, cartões, faturas, metas e investimentos em um só lugar e mostra como o mês deve terminar. Produto próprio, em produção em [cashly.app.br](https://cashly.app.br).

> Esta é a vitrine do projeto. O código é privado e posso apresentá-lo em uma entrevista. O cadastro está fechado no momento. Todos os dados das imagens são fictícios.

![Dashboard do Cashly com saldo, previsão do mês, entradas, faturas e despesas](img/dashboard.png)

## O problema

Saldo em um banco, fatura em outro aplicativo e parcelas em uma planilha. Com tudo separado, é difícil responder à pergunta que importa: **quanto vai sobrar no fim do mês?**

O Cashly junta essas informações e calcula a previsão a partir do saldo de hoje, das contas fixas pendentes e das faturas em aberto.

## Principais recursos

**Visão do mês.** Saldo dia a dia com previsão, mapa de calor dos gastos, receitas e despesas de seis meses e comparação com o mês anterior.

![Gráficos de saldo, mapa de calor, receitas, despesas e categorias](img/graficos.png)

**Cartões e faturas.** Compras parceladas, vencimentos e separação do que outra pessoa deve em uma compra feita no seu cartão.

![Faturas parceladas com valores a receber de terceiros](img/faturas.png)

**Simulador de financiamento.** Compara os sistemas Price e SAC, com a tabela de amortização completa.

![Simulador de financiamento com tabela de amortização](img/financiamento.png)

Também tem metas de gastos por categoria, contas fixas, recorrências, investimentos, relatórios e avisos de pendências.

## Assistente de IA no WhatsApp

Integrei o Cashly ao Muse, um assistente de IA, para cuidar das finanças por conversa, sem abrir o aplicativo. A integração é de uso pessoal.

| O que ele faz | Como funciona |
|---|---|
| **Registra transações** | Recebe uma mensagem de texto ou um áudio, como "gastei 45 reais no mercado", identifica os dados e grava no banco |
| **Envia resumos** | Consulta os lançamentos e responde com a situação das finanças |
| **Avisa o que vence** | Verifica as faturas a pagar e as contas fixas e manda um lembrete |
| **Faz backup** | Salva uma cópia dos dados toda semana |

O Muse interpreta a mensagem e acessa o banco do Cashly pela API do Supabase. Por usar o mesmo banco, o que é registrado pelo WhatsApp também aparece no aplicativo.

## Decisões técnicas

- **Regras de acesso no banco.** O Row Level Security do PostgreSQL restringe cada usuário aos próprios dados. A proteção não depende da tela.
- **Saldo que não fica desatualizado.** O saldo inicial do mês é recalculado a partir do último valor confirmado. Corrigir um lançamento antigo corrige também os meses seguintes que não têm um valor confirmado.
- **Consultas acima de 1.000 linhas.** O Supabase limita as linhas de cada consulta sem avisar. As listas longas são buscadas em páginas, com ordem estável, para que nenhum lançamento fique fora da conta.
- **Transferências não viram gasto.** Mover dinheiro entre contas altera o saldo de cada uma, mas não entra em receitas nem em despesas.

## Arquitetura

```mermaid
flowchart LR
    U[Navegador] --> A[React + TanStack Start<br>Cloudflare Workers]
    U --> B[Supabase Auth]
    U --> C[(PostgreSQL<br>com RLS)]
    B -. identifica o usuário .-> C
    W[WhatsApp<br>texto ou áudio] <--> M[Muse<br>assistente de IA]
    M <-->|API do Supabase| C
```

## Tecnologias

| Camada | Uso |
|---|---|
| Interface | React 19, TypeScript, Tailwind CSS, shadcn/ui e Recharts |
| Aplicação | TanStack Start, com Router e Query |
| Dados e login | Supabase, com PostgreSQL e Auth |
| Automação com IA | Muse, pelo WhatsApp |
| Hospedagem | Cloudflare Workers |

---

Desenvolvido por **Jorge Wagner** · [Portfólio](https://jorgewagner.dev.br) · [LinkedIn](https://www.linkedin.com/in/jorge-wagner-4532b0194) · [GitHub](https://github.com/jorgewagner-dev)
