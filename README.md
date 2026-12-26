<img src="./assets/readme/cabecalho.svg" width="100%" alt="Planejador Financeiro: quanto sobra de verdade, uma caixinha para cada objetivo, funciona até sem internet"/>

<br>

<div align="center">
  <samp>
    Aplicativo de finanças pessoais que organiza o dinheiro em caixinhas,<br>
    projeta o saldo mês a mês e mostra quanto sobra de verdade,<br>
    no celular e no computador, inclusive sem internet.
  </samp>
  <br><br>
  <img src="https://img.shields.io/badge/React-000000?style=for-the-badge&logo=react&logoColor=deaaf9" alt="React"/>
  <img src="https://img.shields.io/badge/Vite-000000?style=for-the-badge&logo=vite&logoColor=deaaf9" alt="Vite"/>
  <img src="https://img.shields.io/badge/Supabase-000000?style=for-the-badge&logo=supabase&logoColor=deaaf9" alt="Supabase"/>
  <img src="https://img.shields.io/badge/PWA-000000?style=for-the-badge&logo=pwa&logoColor=deaaf9" alt="PWA"/>
  <img src="https://img.shields.io/badge/status-em_produção-8323B5?style=for-the-badge&labelColor=000000" alt="Status: em produção"/>
</div>

<br>

<div align="center">
  <a href="https://rhebecca-taih.github.io/planejador-financeiro-vitrine/"><img src="./assets/readme/demonstracao.webp" width="100%" alt="Animação do aplicativo em uso: a previsão de sobra do mês e do mês seguinte, o plano em calendário, as caixinhas com as metas e os gastos por etiqueta"/></a>
  <br><br>
  <a href="https://rhebecca-taih.github.io/planejador-financeiro-vitrine/"><img src="https://img.shields.io/badge/⋆˚✮_abrir_a_demonstração_ao_vivo-8323B5?style=for-the-badge" alt="Abrir a demonstração ao vivo"/></a>
  <br>
  <sub>O aplicativo em uso, com dados de exemplo, sem login</sub>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Contexto</samp></h2>

<br>

<img align="left" width="36" src="./assets/readme/icone-info-4.svg" alt=""/> Planilhas e aplicativos de controle de gastos mostram o que já aconteceu. O Planejador mostra o que vai acontecer: o dinheiro é separado em caixinhas, as contas fixas, as entradas previstas e as faturas do cartão entram em um plano mês a mês, e o aplicativo projeta os próximos meses para responder à pergunta que importa: quanto dá para gastar agora sem faltar para as contas que ainda vão chegar.

<br>

<h2 align="center"><samp>⋆˚✮ Funcionalidades</samp></h2>

<div align="center">
  <img src="./assets/readme/cartao-caixinhas.svg" width="412" alt="Caixinhas: Dinheiro separado por objetivo; Meta e rendimento; Caixinha trancada; Entrada dividida entre elas"/>
  <img src="./assets/readme/cartao-plano-do-mes.svg" width="412" alt="Plano do mês: Contas fixas e esporádicas; Faturas, parcelas e juros; Confirmação com um toque; Aviso de contas a vencer"/>
  <img src="./assets/readme/cartao-previsao-de-sobra.svg" width="412" alt="Previsão de sobra: Próximos meses projetados; Reserva para contas futuras; Origem de cada valor; Gráfico do dinheiro no mês"/>
  <img src="./assets/readme/cartao-dia-a-dia.svg" width="412" alt="Dia a dia: Resumo dos últimos 7 dias; Limite mensal por etiqueta; Desejo em espera de 24 horas; Backup e restauração"/>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Destaques técnicos</samp></h2>

<br>

<img align="left" width="36" src="./assets/readme/icone-engrenagem.svg" alt=""/> **Motor de projeção em lógica pura:** todo o cálculo financeiro vive em um módulo sem dependência de interface, testável de forma isolada.

<img align="left" width="36" src="./assets/readme/icone-agenda.svg" alt=""/> **Mês de caixa único:** compra no crédito conta no mês da fatura, e conta paga adiantada conta no mês do pagamento; gráfico, sobra e plano usam a mesma regra.

<img align="left" width="36" src="./assets/readme/icone-moeda.svg" alt=""/> **Saldo sempre real:** gastos e transferências ficam limitados ao saldo da caixinha, e uma previsão que não fecha aparece como "Falta R$ X".

<img align="left" width="36" src="./assets/readme/icone-nuvem.svg" alt=""/> **Modo sem internet:** lançamentos feitos offline entram em uma fila local com identificadores temporários e são enviados ao reconectar, cada um uma única vez.

<img align="left" width="36" src="./assets/readme/icone-desfazer.svg" alt=""/> **Ações seguras:** toda exclusão pede confirmação, ações podem ser desfeitas por 7 segundos e os botões que gravam ignoram o clique repetido.

<img align="left" width="36" src="./assets/readme/icone-camadas.svg" alt=""/> **Dados isolados por usuário:** cada tabela no Supabase é protegida por Row Level Security; cada pessoa lê e grava apenas os próprios dados.

<img align="left" width="36" src="./assets/readme/icone-trava.svg" alt=""/> **Trava local por PIN:** derivado com PBKDF2 e guardado só no aparelho.<br><br>

<img align="left" width="36" src="./assets/readme/icone-alvo.svg" alt=""/> **Conferência com o banco:** compara o saldo do aplicativo com o saldo real e oferece o lançamento que acerta a diferença.

<img align="left" width="36" src="./assets/readme/icone-olho.svg" alt=""/> **Prévia com dados fictícios:** um banco simulado gera o aplicativo inteiro em um único HTML, com estados prontos, sem login e sem tocar nos dados reais. É ela que roda na demonstração ao vivo.

<img align="left" width="36" src="./assets/readme/icone-certo.svg" alt=""/> **Testes automatizados de interface:** 20 suítes em jsdom cobrem as telas e os cálculos, sem acesso à internet.<br><br>

<img align="left" width="36" src="./assets/readme/icone-baixar.svg" alt=""/> **PWA instalável:** cache versionado, atalhos no ícone e layout próprio para computador, com menu lateral e duas colunas.

<img align="left" width="36" src="./assets/readme/icone-atualizar.svg" alt=""/> **Publicação contínua:** cada atualização da versão principal é construída e publicada automaticamente no Cloudflare.

<img align="left" width="36" src="./assets/readme/icone-pincel.svg" alt=""/> **Personalização:** cor de destaque escolhida pelo usuário, aplicada por variáveis CSS em todo o aplicativo.<br><br>

<br>

<h2 align="center"><samp>⋆˚✮ Aprofundamento do Projeto</samp></h2>

<h3 align="center"><samp>✮ Como funciona</samp></h3>

<div align="center">
  <img src="./assets/readme/etapa-ao-abrir-o-aplicativo.svg" width="412" alt="1. Ao abrir o aplicativo: Entra com a conta e, se ativo, com o PIN; Carrega caixinhas, contas e cartões; Monta o plano do mês; Mostra o saldo, a sobra e a semana"/>
  <img src="./assets/readme/etapa-ao-projetar-os-meses.svg" width="412" alt="2. Ao projetar os meses: Parte do saldo real de hoje; Reserva o valor das contas futuras; Inclui pendências de meses anteriores; Calcula quanto vai sobrar"/>
  <img src="./assets/readme/etapa-ao-registrar-um-valor.svg" width="412" alt="3. Ao registrar um valor: Sugere como distribuir cada entrada; Barra o que deixaria saldo negativo; Transforma item confirmado em lançamento; Oferece desfazer por 7 segundos"/>
  <img src="./assets/readme/etapa-ao-ficar-sem-internet.svg" width="412" alt="4. Ao ficar sem internet: Guarda os lançamentos no aparelho; Envia ao reconectar; Registra cada um uma única vez; Mostra o mesmo em todos os aparelhos"/>
</div>

<h3 align="center"><samp>✮ Pré-Requisitos</samp></h3>

<img align="left" width="36" src="./assets/readme/icone-info-4.svg" alt=""/> O Planejador é um produto em uso, e o código-fonte é mantido em repositório privado. Este repositório está publicado como peça de portfólio e reúne a apresentação do projeto e a demonstração ao vivo, que roda direto no navegador, sem instalação. Os botões no topo da demonstração alternam entre celular e computador e mostram estados prontos, como meta batida, pendência de mês passado e modo sem internet.

<div align="center">
  <img src="./assets/readme/ferramenta-react-18.svg" width="412" alt="React 18: interface"/>
  <img src="./assets/readme/ferramenta-vite-5.svg" width="412" alt="Vite 5: build e prévia"/>
  <img src="./assets/readme/ferramenta-supabase.svg" width="412" alt="Supabase: login e banco, com Row Level Security"/>
  <img src="./assets/readme/ferramenta-service-worker.svg" width="412" alt="Service Worker: instalação e cache versionado"/>
  <img src="./assets/readme/ferramenta-jsdom.svg" width="412" alt="jsdom: testes automatizados de interface"/>
  <img src="./assets/readme/ferramenta-cloudflare.svg" width="412" alt="Cloudflare: publicação contínua"/>
</div>

<br>

<h2 align="center"><samp>⋆˚✮ Stack</samp></h2>

<div align="center">
  <img src="./assets/readme/stack-react-18.svg" width="98" alt="React 18"/>
  <img src="./assets/readme/stack-vite-5.svg" width="98" alt="Vite 5"/>
  <img src="./assets/readme/stack-supabase.svg" width="98" alt="Supabase"/>
  <img src="./assets/readme/stack-javascript.svg" width="98" alt="JavaScript"/>
  <img src="./assets/readme/stack-css.svg" width="98" alt="CSS"/>
  <img src="./assets/readme/stack-pwa.svg" width="98" alt="PWA"/>
  <img src="./assets/readme/stack-capacitor.svg" width="98" alt="Capacitor"/>
  <img src="./assets/readme/stack-cloudflare.svg" width="98" alt="Cloudflare"/>
</div>

<br>
<br>

<div align="center">
  <samp>Feito por <a href="https://linkedin.com/in/rhebecca-tainara">Rhebecca Santos</a></samp>
  <br>
  <sub>Licença em <a href="./LICENSE">LICENSE</a></sub>
</div>

<br>

<img src="./assets/readme/rodape.svg" width="100%" alt=""/>
