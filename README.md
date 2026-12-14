<p align="center"><img src="marca/marca-davi-lima.png" width="120" alt="Marca Davi Lima"></p>

<h1 align="center">Cronograma de Entregas · Arquitetura</h1>
<p align="center">Desenvolvido por <b>Davi Lima</b></p>

Painel que transforma a base de entregas de um escritório de arquitetura numa apresentação pronta, com cada slide desenhado como uma prancha técnica: carimbo, eixos, cotas e uma planta baixa a lápis como marca d'água. Os dados vêm de uma planilha Excel alimentada por Power Query, e a apresentação sai em PDF ou em PowerPoint editável.

![Painel](imagens/painel.png)

## Slides

| Capa | Visão do ano |
|---|---|
| ![Capa em cópia heliográfica](imagens/slide-capa.png) | ![Visão do ano](imagens/slide-visao-do-ano.png) |
| **Ritmo mensal** | **Cronograma por projeto** |
| ![Ritmo mensal](imagens/slide-ritmo-mensal.png) | ![Cronograma por projeto](imagens/slide-cronograma.png) |
| **Próximas entregas** | **Onde o prazo escorrega** |
| ![Próximas entregas](imagens/slide-proximas-entregas.png) | ![Onde o prazo escorrega](imagens/slide-gargalo.png) |

## PowerPoint editável

O PowerPoint não é uma imagem dos slides: textos, barras, linhas e carimbo saem como formas e caixas de texto que podem ser editadas, com hachura nativa do PowerPoint e as fontes do Windows.

![Slide aberto no PowerPoint](imagens/powerpoint-editavel.png)

## Planilha base

A planilha segue o mesmo padrão visual das pranchas e guarda tudo em tabelas. Uma query do Power Query lê a exportação do sistema de projetos e trata os dados: limpa os textos, descarta linhas repetidas e calcula a situação e os dias de atraso de cada etapa.

| Leia-me | Resumo |
|---|---|
| ![Aba Leia-me](imagens/planilha-leia-me.png) | ![Aba Resumo](imagens/planilha-resumo.png) |

## Atualização dos dados

O botão "Atualizar dados" roda a query, salva a planilha e redesenha os slides. Enquanto isso, o painel mostra o andamento, e depois exibe o horário da última atualização.

![Atualizando os dados](imagens/painel-atualizando.png)

## Recursos

- Sete slides: capa, visão do ano, ritmo mensal, cronograma por projeto, próximas entregas, gargalos por etapa e encerramento.
- Escolha e ordem dos slides, título e subtítulo da capa e data de posição editáveis.
- Exportação em PDF (16:9) e em PowerPoint editável, salvos numa pasta ao lado da planilha.
- Planilha com Power Query, seis abas e cinco tabelas formatadas: Leia-me, Resumo, Entregas, Parâmetros, Etapas e Dicionário.
- Horário da última atualização em destaque, com aviso quando os dados estão com mais de um dia.
- Modo apresentação em tela cheia.

## Como funciona

- Instala com dois cliques, sem administrador, e cria atalhos na Área de Trabalho e no Menu Iniciar.
- O painel abre numa janela própria do Edge e conversa com a planilha pelo Excel do computador.
- Para usar dados reais, basta trocar a fonte da query mantendo os nomes das colunas.

> Este repositório é uma vitrine do projeto. Todos os dados são fictícios. O código-fonte e o instalador não são públicos.

---

© Davi Lima. Todos os direitos reservados. Uso, cópia ou distribuição somente com autorização do autor.
