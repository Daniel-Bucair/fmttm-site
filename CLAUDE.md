# Site da FMTTM

Site institucional da **Federação Matogrossense de Tênis de Mesa — FMTTM** (CNPJ 07.898.945/0001-11, e-mail fedmt@cbtm.org.br, Instagram @tenisdemesa.mt). A sigla correta é FMTTM, nunca "FTMMT".

O que falta fazer está em @PENDENCIAS.md. Ao concluir um item, tire-o de lá no mesmo commit.

## Como o projeto funciona

- HTML, CSS e JS puros, sem build e sem framework. Para ver o site, abra `index.html` no navegador.
- Publicação: todo `git push` na branch `main` do GitHub (`Daniel-Bucair/fmttm-site`) publica sozinho no Vercel. Não há etapa de revisão, então confira no navegador antes de enviar.
- Trabalhe sempre a partir da versão mais nova: `git pull` antes de começar.
- Mensagens de commit em português, no padrão `feat:`, `fix:`, `style:`, `chore:`.

## Regras que já custaram retrabalho

- **Cache.** O `vercel.json` manda o navegador guardar tudo de `/assets/` por 1 ano. Ao alterar um CSS, JS, imagem ou PDF que já existe, aumente o `?v=` no link que aponta para ele (em todas as páginas que o usam), ou o visitante continua vendo a versão antiga.
- **CSS do cabeçalho é duplicado.** Cada página interna tem seu próprio CSS em `assets/css/`. O cabeçalho com foto de fundo já existe em Clubes (`.pagina-cabecalho--foto` e `.pagina-cabecalho__foto` em `assets/css/clubes.css`); para outra página, copie as duas regras para o CSS dela.
- **Fotos.** Converter para `.webp`, horizontais, com `alt` descritivo. Evitar artes com texto e fotos com marca-d'água de fotógrafo.
- **Eventos.** Cada evento tem página própria (`evento-copa-mt-3.html`, `evento-liga-mt-4.html`...). O antigo `evento.html` virou `evento-copa-mt-4.html`, e o `vercel.json` redireciona `/evento` para lá. Nomes oficiais: "TMB Estadual 2026 — IV Copa Mato Grosso" e "TMB Regional 2026 — II Liga Mato Grosso" (etapa em algarismo romano). Um evento aparece em três lugares, que precisam mudar juntos: `index.html` (faixa do topo e flyers), `eventos.html` e a página do evento. A página Calendário foi retirada em 21/12/2026 e o `vercel.json` redireciona `/calendario` para `/eventos`. Eventos usa a linha do tempo por mês (`timeline-evento`), com estilo em `calendario.css`, que continua sendo usado. Em `eventos.html` a linha fica na aba Próximos (do mais próximo ao mais distante) ou na aba Realizados (do mais recente ao mais antigo), conforme o `data-status`.
- **Circulares e resultados** ficam em `assets/docs/circulares/` e `assets/docs/resultados/`, com nome no padrão dos que já estão lá.
- **Agendas de jogos** (grade, programação, premiação etc.) ficam em `agendas/`, fora de `/assets/` de propósito: assim o Vercel não guarda o arquivo por 1 ano e a versão corrigida aparece na hora. São geradas no projeto `agendajogos-tm` (pasta `agendamentos/`); ao atualizar, basta copiar por cima com o mesmo nome. Exceção: na agenda das duplas, retire as seções "Inscrições ajustadas" e "Verificação", que são de uso interno.
- **Ranking MT** é gerado, não editado à mão: `ranking.html` (2026, temporada atual) e `ranking-2025.html`. O menu é um submenu por ano (`.site-nav__grupo`) repetido em todas as páginas; ao abrir um ano novo, acrescente o link em todas e ajuste `ANO_ATUAL` no gerador. Rode `py projetos\ranking-estadual\pagina_site.py eventos\ranking-estadual-AAAA.xlsx projetos\site-fmttm AAAA` a partir da pasta da Federação; a página é refeita inteira. Estilo em `assets/css/ranking.css`. Publica só nome, clube, pontos e torneios.
- **Atas e relatórios** de Governança (`assets/docs/atas/` e `assets/docs/relatorios/`) são cópias sem dados pessoais, geradas por `py projetos\documentos-site\preparar.py` a partir da pasta da Federação. Nunca copie o original de `administrativo\atas\` direto para o site. Para uma ata nova, acrescente-a na lista `ATAS` do script, rode `py projetos\documentos-site\verificar.py <arquivo.pdf>`, confira o PDF gerado a olho e crie o cartão em `governanca.html`; se o PDF já estiver no ar, aumente o `?v=` do link.
- **Ícones de Governança**: cada cartão usa um desenho do conjunto `<symbol id="ico-...">` no começo de `governanca.html`. Documento novo: copie um cartão do mesmo tipo e troque só o `href="#ico-..."` se precisar. A cor vem da seção (regulamentos azul, atas verde, relatórios azul-claro).
- **Menu sem "Início"**, por decisão do presidente em 31/12/2026: o link para a página inicial é o logo do cabeçalho.
- **Curso de árbitro** (`curso/arbitro.html`, no ar em `/curso/arbitro`) é gerado, não editado à mão: a página, `assets/css/curso.css`, `assets/img/curso-arbitro/` e o PDF em `assets/docs/curso/` saem da apostila (`projetos\curso-arbitragem-fmttm\apostila\`, na pasta da Federação) pelo script `gerar_pagina.py`. A página fica numa subpasta, então os links dela começam com `../`. Item novo no menu: gerar de novo, porque a moldura vem de `governanca.html`. O menu Curso é um submenu repetido em todas as páginas; curso novo entra nele.
- **Convênios** da Transparência ficam no array `CONVENIOS`, no script do fim de `transparencia.html`: cada objeto gera a linha e a ficha do Art. 23. `situacao: 'Aprovado'` é projeto aprovado com termo a assinar, e soma nos totais; quando o termo for assinado, trocar para `'Em execução'`, retirar o `aviso` e preencher assinatura, publicação e valor liberado (prazo: 10 dias após o extrato no DOE). Campo `null` aparece como "A divulgar". Remunerações só por função, sem nome nem CPF.

## Dados pessoais

Os documentos da federação trazem muito dado pessoal. Não publicar: atas com e-mail ou IP de assinantes e listas de presença, certificados de árbitros, documentos de clubes, planilhas de registro de atletas (TRA). Na dúvida, pergunte antes de colocar o arquivo no site.

## Decisões já tomadas

- O clube de Primavera do Leste aparece como **AER** no site, embora na CBTM o registro seja "Primavera Atlético Clube". É o mesmo clube.
- Os cards de clubes não mostram quantidade de atletas.
- Ara-Xingu, Tênis de Mesa Virtual e AABB Cuiabá não entram na lista de clubes.
- Circulares de eventos já realizados ficam com o PDF que está no ar; só eventos futuros precisam da versão oficial.
- O relatório de distribuição das TRA Ouro 2027 está em Governança completo, com nomes e ano de nascimento dos atletas, por decisão do presidente em 21/12/2026. É exceção, não regra para outras listas de atletas.
- A página de Transparência segue o modelo de https://idecmt.com/transparencia.
