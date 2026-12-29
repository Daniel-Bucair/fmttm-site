# Pendências do site da FMTTM

Situação em 21/12/2026. Ordenado pelo que vence primeiro.

## 1. Resultados de 2026

A IV Copa Mato Grosso foi encerrada no site (`evento-copa-mt-4.html`); o botão "Individual" aponta para os resultados no CBTM Web (evento 6195).

- [ ] Publicar os resultados em PDF em `assets/docs/resultados/` dos eventos que ainda não os têm (Copa MT I a IV, Liga MT I, III e IV). As planilhas exportadas do CBTM Web estão em `eventos\inscrições e resultados\`, na pasta da Federação.
- [ ] Agendas da IV Copa: os arquivos em `agendas/` ainda usam o nome antigo `2026-11-28-rak-*`. Renomear exige atualizar os links da página do evento.
- [ ] Calendário 2027: as 9 etapas da planilha "FMTTM Calendário", pelos dias coloridos de 21/12, já estão em `eventos.html` como PREVISTO, sem página própria: Ligas em 13/02, 19/06, 14/08 e 16/10; Copas MT em 26–28/03, 30/04–02/05, 10–12/09 e 05–07/11; Copa Brasil de 23 a 25/07, em Cuiabá (Resolução nº 02/2026; o Caderno de Encargos 2027 ainda diz 22 a 25/07). Ainda falta confirmar:
  - as sedes das quatro Ligas, que aparecem como "Sede a definir". As Copas MT e a Copa Brasil estão em Cuiabá, com sede e datas conforme o Caderno de Encargos 2027.
  Quando sair cada circular, criar a página do evento e trocar o cartão `<div>` por um link.
- [ ] 2025: o filtro de ano já existe em Eventos, mas não há eventos de 2025 cadastrados no site. As 5 Copas MT (CBTM 4542, 4544, 4545, 4546 e 4547) e a Copa Brasil de 2025 (4554 olímpico e 4551 paralímpico) estão em `eventos\inscrições e resultados\` e já entram no `ranking-2025.html`.

## 2. Fotos

A home (topo), os cabeçalhos das páginas internas (todos com a foto de Clubes) e um slide do Destaques têm foto real.

- [ ] Opcional: foto própria no cabeçalho de cada página. Hoje Eventos, as páginas de evento, Calendário, Transmissões, Governança, Transparência e Notas usam a mesma foto de Clubes (`cabecalho-clubes.webp`); para trocar, basta mudar o `src` da `<img class="pagina-cabecalho__foto">` da página.
- [ ] Destaques da home (`index.html`), 4 slides ainda sem foto:
  - Slide 1: Copa Brasil Ouro em Cuiabá (4 a 7 de junho, ginásio da UFMT)
  - Slide 2: Liga Mato Grosso no interior
  - Slide 4: as 20 mesas novas
  - Slide 5: novos árbitros

Fotos que servem: horizontais, de jogo, pódio, arbitragem, estrutura e público.

## 3. Transparência

- [ ] Declaração de Transparência Ativa: está publicada em nome do presidente e precisa da aprovação dele.
- [ ] Endereço: o cadastro na Receita diz Várzea Grande; o rodapé do site diz "Cuiabá — Mato Grosso". Definir qual vale.
- [ ] Balanço e DRE de 2025 (os dois cards ainda dizem "Em breve").
- [ ] Alvará e cartão CNPJ.
- [ ] Convênio 1841-2025: a ficha do Art. 23 está preenchida. Confirmar a data de protocolo da prestação de contas (usado o ofício de 08/09/2026; o prazo era 29/06/2026) e publicar o resultado da análise quando sair.
- [ ] Projeto 1341-2026 (Calendário de Eventos 2027): aprovado, R$ 500.670,23, já somado nos totais; termo a assinar na semana de 21/12/2026. Com o termo, preencher assinatura, extrato no DOE e valor liberado na ficha, em até 10 dias após o extrato. O `projeto-secel-2027.pdf` da Governança e o Caderno de Encargos ainda citam R$ 500.901,63.

## 4. Governança

- [ ] Ata que formaliza Danilo Cardoso Ferreira como vice-presidente desde 21/12/2026 (em confecção): publicar em Atas de Assembleias, pelo `preparar.py`.
- [ ] CPF do presidente aparece no carimbo da assinatura digital de 3 PDFs que já estão no ar: circulares da Copa MT 1ª e 4ª etapas e da Liga MT 2ª etapa. Trocar por cópias sem o CPF e aumentar o `?v=` dos links.

## 5. Conferência geral

- [ ] Rever o site no ar página por página; a última publicação (27/10) não teve conferência registrada.
