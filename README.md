<div align="center">
  <img src="./assets/readme/cabecalho.svg" width="100%" alt="Planejador Financeiro"/>
</div>

<!-- Seção: Visão Geral -->
<div align="center">
  <font size="4" color="#8323B5"><b>⋆.˚✮𖹭✮˚.⋆ VISÃO GERAL ⋆.˚✮𖹭✮˚.⋆</b></font>
</div>

<br>

<div align="center">
  <samp>
    Aplicativo de finanças pessoais que organiza o dinheiro em caixinhas,<br>
    projeta o saldo mês a mês e mostra quanto sobra de verdade,<br>
    no celular e no computador, inclusive sem internet.
  </samp>
</div>

<br>

<div align="center">
  <img src="https://img.shields.io/badge/React-000000?style=for-the-badge&logo=react&logoColor=deaaf9" alt="React" />
  <img src="https://img.shields.io/badge/Vite-000000?style=for-the-badge&logo=vite&logoColor=deaaf9" alt="Vite" />
  <img src="https://img.shields.io/badge/Supabase-000000?style=for-the-badge&logo=supabase&logoColor=deaaf9" alt="Supabase" />
  <img src="https://img.shields.io/badge/PWA-000000?style=for-the-badge&logo=pwa&logoColor=deaaf9" alt="PWA" />
  <img src="https://img.shields.io/badge/JavaScript-000000?style=for-the-badge&logo=javascript&logoColor=deaaf9" alt="JavaScript" />
  <img src="https://img.shields.io/badge/status-em_produção-8323B5?style=for-the-badge" alt="Status: em produção" />
</div>

<br>

<div align="center">
  <a href="https://rhebecca-taih.github.io/planejador-financeiro-vitrine/"><b>⋆˚✮ Abrir a demonstração ao vivo ✮˚⋆</b></a>
  <br>
  <sub>o aplicativo de verdade, com dados de exemplo, sem login</sub>
</div>

<br>

## <img src="./assets/readme/titulo-contexto.svg" width="100%" alt="⋆˚✮ Contexto"/>

Planilhas e aplicativos de controle de gastos mostram o que já aconteceu. O Planejador mostra o que vai acontecer: o dinheiro é separado em caixinhas (a do dia a dia, a das contas, as de cada objetivo), as contas fixas, as entradas previstas e as faturas do cartão entram num plano mês a mês, e o aplicativo projeta os próximos meses para responder a pergunta que importa: quanto dá para gastar agora sem faltar para as contas que vêm depois. Funciona como aplicativo instalado no celular e no computador, com a conta sincronizada entre os aparelhos.

## <img src="./assets/readme/titulo-funcionalidades.svg" width="100%" alt="⋆˚✮ Funcionalidades"/>

| Recurso | O que faz |
| :--- | :--- |
| Caixinhas | Separa o dinheiro por objetivo, com cor, ícone, meta, rendimento e a opção de trancar uma caixinha para que ela nunca seja usada sem escolha explícita |
| Plano do mês | Reúne contas fixas, contas esporádicas, entradas previstas e quanto guardar; cada item é confirmado com um toque ("Paguei", "Recebi") |
| Previsão de sobra | Projeta os próximos meses e calcula quanto precisa ficar reservado para as contas futuras; uma folha detalha de onde vem cada valor da sobra |
| Cartão de crédito | Controla faturas com compras, parcelas, juros e contas fixas cobradas no cartão; cada compra pesa no mês em que a fatura é paga |
| Entrou dinheiro | Ao registrar uma entrada, sugere como distribuí-la, começando pelas contas, e permite dividir o valor em partes entre as caixinhas |
| Resumo da semana | Mostra os gastos dos últimos 7 dias, a comparação com a semana anterior e as etiquetas que mais pesaram |
| Limites por etiqueta | Define um limite mensal por categoria e acompanha a sequência de dias dentro dos limites |
| Lista de desejos | Coloca uma compra em espera de 24 horas antes de decidir |
| Conferir com o banco | Compara o saldo do aplicativo com o saldo real e oferece o lançamento que acerta a diferença |
| Avisos | Lembra contas a vencer e pendências de meses anteriores, com lixeira para restaurar o que foi dispensado |
| Backup | Gera uma cópia dos dados em arquivo e restaura essa cópia em um acesso novo |

## <img src="./assets/readme/titulo-destaques-tecnicos.svg" width="100%" alt="⋆˚✮ Destaques técnicos"/>

- **Motor de projeção em lógica pura** — todo o cálculo financeiro (plano do mês, projeção, sobra, faturas, resumo semanal) vive num módulo sem dependência de interface, testável de forma isolada.
- **Mês de caixa único** — compra no crédito conta no mês da fatura e conta paga adiantada conta no mês do pagamento; todos os cálculos usam a mesma regra, então gráfico, sobra e plano sempre correspondem entre si.
- **Saldo nunca negativo** — gastos e transferências acima do saldo da caixinha são barrados, sugestões ficam limitadas ao saldo real e uma previsão que não fecha aparece como "Falta R$ X".
- **Modo sem internet** — lançamentos feitos offline entram numa fila local com identificadores temporários e são enviados ao reconectar, cada um uma única vez.
- **Ações seguras** — toda exclusão pede confirmação, ações desfazíveis ficam disponíveis por 7 segundos e os botões que gravam ignoram o clique repetido.
- **Dados isolados por usuário** — cada tabela no Supabase é protegida por Row Level Security; cada pessoa só lê e grava os próprios dados.
- **Trava local por PIN** — o aplicativo pode ser bloqueado com PIN, derivado com PBKDF2 e guardado só no aparelho.
- **Prévia com dados fictícios** — um banco simulado gera o aplicativo inteiro num único HTML, com estados prontos (sem internet, pendência atrasada, visão de usuário comum), sem login e sem tocar nos dados reais. É ela que roda na demonstração ao vivo.
- **Testes automatizados de interface** — 20 suítes em jsdom cobrem as telas e os cálculos, sem acesso à internet.
- **PWA instalável** — service worker com cache versionado, atalhos no ícone (lançar gasto, abrir o plano, abrir o extrato) e layout próprio para computador, com menu lateral e duas colunas.
- **Publicação contínua** — cada atualização da versão principal é construída e publicada automaticamente no Cloudflare.
- **Personalização** — cor de destaque escolhida pelo usuário (roxo, rosa claro ou vermelho), aplicada por variáveis CSS em todo o aplicativo.

## <img src="./assets/readme/titulo-demonstracao.svg" width="100%" alt="⋆˚✮ Demonstração"/>

⋆˚✮ Telas reais do aplicativo, com dados de exemplo.

| Início | Plano | Caixinhas |
| :---: | :---: | :---: |
| <img src="./prints/celular-inicio.png" width="240" alt="Início no celular" /> | <img src="./prints/celular-plano.png" width="240" alt="Plano no celular" /> | <img src="./prints/celular-caixinhas.png" width="240" alt="Caixinhas no celular" /> |

| Extrato | Histórico |
| :---: | :---: |
| <img src="./prints/celular-extrato.png" width="240" alt="Extrato no celular" /> | <img src="./prints/celular-historico.png" width="240" alt="Histórico no celular" /> |

⋆˚✮ No computador, com menu lateral e duas colunas:

<img src="./prints/computador-inicio.png" width="100%" alt="Início no computador" />

<img src="./prints/computador-plano.png" width="100%" alt="Plano no computador" />

<details>
<summary>Mais telas no computador</summary>
<br>
<img src="./prints/computador-caixinhas.png" width="100%" alt="Caixinhas no computador" />
<img src="./prints/computador-extrato.png" width="100%" alt="Extrato no computador" />
<img src="./prints/computador-historico.png" width="100%" alt="Histórico no computador" />
</details>

## <img src="./assets/readme/titulo-aprofundamento-do-projeto.svg" width="100%" alt="⋆˚✮ Aprofundamento do Projeto"/>

### ✮ Como funciona

```text
Pessoa abre o aplicativo (celular ou computador)
│
├─ Entra com a conta e, se ativada, desbloqueia a trava por PIN
├─ Carrega caixinhas, contas, cartões, faturas e lançamentos da conta
│
├─ Monta o plano do mês a partir das contas fixas, entradas e faturas
├─ Projeta os meses seguintes a partir do saldo real de hoje
│   ├─ Conta futura maior que as entradas → reserva o valor na caixinha das contas
│   ├─ Item do plano confirmado           → vira lançamento e sai das pendências
│   └─ Pendência de mês anterior          → entra na previsão a partir de hoje
│
├─ Mostra no Início o saldo, a sobra prevista, o gráfico do mês e o resumo da semana
├─ Registra gastos, entradas e transferências, barrando o que deixaria saldo negativo
│   └─ Sem internet → guarda na fila local e envia ao reconectar
│
└─ Salva tudo na conta, disponível em qualquer aparelho
```

### ✮ Pré-Requisitos

O Planejador é um produto em uso, e o código-fonte é mantido em repositório privado. Este repositório é publicado como peça de portfólio: reúne a apresentação do projeto, as telas e a demonstração ao vivo, que roda o aplicativo completo com dados de exemplo, direto no navegador, sem instalação e sem login.

⋆˚✮ Tecnologias do projeto:

| Ferramenta | Papel |
| :--- | :--- |
| React 18 | interface |
| Vite 5 | build e prévia |
| Supabase | autenticação e banco de dados, com Row Level Security |
| Service Worker | instalação como aplicativo e cache versionado |
| jsdom | testes automatizados de interface |
| Cloudflare | publicação contínua |

### ✮ Demonstração ao vivo

A demonstração abre em [rhebecca-taih.github.io/planejador-financeiro-vitrine](https://rhebecca-taih.github.io/planejador-financeiro-vitrine/). Os botões no topo alternam entre celular e computador e mostram estados prontos do aplicativo: dentro do app, tela de entrada, carregando, cofre abrindo, meta batida, visão de usuário comum, pendência de mês passado e modo sem internet.

## <img src="./assets/readme/titulo-stack.svg" width="100%" alt="⋆˚✮ Stack"/>

`React 18` · `Vite 5` · `Supabase` · `JavaScript` · `CSS` · `Service Worker (PWA)` · `Capacitor` · `jsdom` · `esbuild` · `Cloudflare Workers`

## <img src="./assets/readme/titulo-autora.svg" width="100%" alt="⋆˚✮ Autora"/>

Feito por [Rhebecca Santos](https://linkedin.com/in/rhebecca-tainara)

<sub>Licença em [LICENSE](./LICENSE)</sub>

<div align="center">
  <img src="./assets/readme/rodape.svg" width="100%" alt="Feito com amor por Rhebecca"/>
</div>
