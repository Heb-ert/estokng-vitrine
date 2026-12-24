# EstokNG

Controle de estoque externo para promotores de loja: visitas, fotos, contagem e validade dos produtos nas redes. Participei com **consultoria** e com o **deploy em servidor VPS**. O código do sistema é privado e o desenvolvimento não é de minha autoria.

> **Todos os dados são fictícios.** Pessoas, redes, lojas, produtos e quantidades foram criados para a demonstração.

[![Abrir demonstração](img/abrir.svg)](https://heb-ert.github.io/estokng-vitrine/)

[![Tela Início da demonstração, com lojas em dia, validade do estoque, promotores e pendências](img/inicio.png)](https://heb-ert.github.io/estokng-vitrine/)

## O que o sistema resolve

- **Validade:** mostra o que venceu e o que vence nos próximos dias, por produto e por loja.
- **Visitas:** registra fotos, tempo em loja e distância do check-in.
- **Contagem:** o promotor lança caixas e validade pelo celular, mesmo sem internet.
- **Avarias:** documentos escaneados e quantidades por produto e loja.

## Demonstração navegável

O arquivo [`index.html`](index.html) traz o painel e uma visita simulada no app do promotor. Abra em [heb-ert.github.io/estokng-vitrine](https://heb-ert.github.io/estokng-vitrine/) ou baixe o arquivo: ele também funciona sem internet.

As telas foram **redesenhadas para esta vitrine**. A interface do sistema real é diferente.

| Validade | App do promotor |
| :-: | :-: |
| ![Tela Validade, com caixas por produto e faixa de vencimento](img/validade.png) | ![Simulação do app do promotor](img/app.png) |

## Minha participação

- Consultoria no projeto.
- Publicação do sistema em servidor VPS.

## Tecnologias

- **Sistema:** Python, Django e PostgreSQL, com app instalável no celular.
- **Demonstração:** um único arquivo HTML, sem bibliotecas.

## Contato

[Hebert Souza Santos no LinkedIn](https://www.linkedin.com/in/hebertsouzasantos). Fonte Plus Jakarta Sans, sob a [SIL Open Font License](LICENCA-FONTE.txt).
