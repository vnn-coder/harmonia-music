# Progresso do Harmonia Music

## Acompanhamento de referências visuais

- [x] Configurar o [registro de referências e evolução visual](docs/REFERENCIAS.md).
- [x] Revisão geral da Home — aplicar os estilos da abertura e validar o layout e o link do catálogo. [Piano de Cauda na abertura da Home](docs/REFERENCIAS.md#piano-de-cauda-na-abertura-da-home)

Quando houver uma proposta aprovada, inclua no checklist da etapa correspondente apenas a próxima ação verificável e o link para a entrada da referência. Atualize proposta, decisões, status e evidências no registro de referências. As ideias em análise ficam fora do cálculo dos oito marcos do projeto.

## 28/11/2026 às 20:38 (horário de Brasília) — Registro inicial

**Progresso estimado para o portfólio: 60% (6 de 10 marcos validados, com pesos iguais).** A contagem inclui os seis marcos concluídos, um em andamento e três pendentes listados abaixo.

O registro se baseia nos testes e nas capturas que o usuário confirmou durante as sessões no VS Code e no Live Server. A cópia na nuvem está no commit `a184715` e ainda precisa ser comparada com a versão local usada nesses testes, que mostra `produtos.html` no plural.

### Etapas concluídas

1. Catálogo com títulos e preços legíveis e layout conferido em 320 px.
2. Busca por nome, aviso com orientação quando há zero resultados e restauração do catálogo ao limpar o campo.
3. Operações do carrinho com atualização de quantidade, contador e total.
4. Navegação por teclado no carrinho, retorno do foco ao fechar, preservação do foco ao alterar ou remover itens e verificação dos nomes acessíveis do diálogo e dos botões de quantidade.
5. Fluxos demonstrativos de PIX, boleto e cartão, com confirmação do pedido e limpeza do carrinho.
6. Caixa de confirmação com a paleta do projeto e resumo de um item conferido em 320 px.

### Etapas em andamento

7. Revisão final no celular e no desktop. O catálogo, o carrinho e as telas de pagamento e confirmação já tiveram testes pontuais. Falta revisar Home, Sobre e Fale Conosco e repetir o fluxo completo com as alterações mais recentes.

### Tarefas pendentes

8. Comparar a cópia na nuvem com a versão local testada e revisar os logs de depuração temporários.
9. Preparar o README com instruções de execução, tecnologias usadas e explicação sobre os pagamentos demonstrativos.
10. Validar a versão publicada do checkout e preparar capturas e exemplos técnicos para apresentar o projeto no portfólio e no 99Freelas.

### Testes realizados

- Catálogo e carrinho em 320 px. Busca com resultado, sem resultado e após limpar o campo.
- Carrinho por teclado com Tab, Shift + Tab, Enter e Esc. Fechamento pelo clique na área externa e retorno ao ícone.
- Aumento e redução de quantidade, remoção com outro item na lista e remoção do último item, com conferência do destino do foco.
- Diálogo com nome “Seu carrinho” e rótulos de quantidade conferidos na aba Accessibility do Chrome.
- Confirmação de PIX, boleto e cartão com o resumo do pedido. Revisão mobile do pagamento em 360 e 390 px e da caixa de confirmação em 320 px.

### Problemas encontrados

- Texto claro sobre fundo claro escondia a introdução do catálogo e o aviso da busca. O contraste foi corrigido e conferido.
- O Live Server chegou a mostrar uma versão anterior do script durante o teste de fechamento do carrinho. O comportamento foi confirmado após conferir a versão carregada.
- Recriar os itens do carrinho fazia o foco sumir. A restauração após aumentar, diminuir e remover foi testada.
- A tag de abertura `<buttom>` impedia que Remover entrasse na sequência de Tab. A correção para `<button>` e a remoção pelo teclado foram confirmadas.
- A correspondência entre a versão testada no VS Code e a cópia na nuvem segue pendente.

### Próximo passo

Revisar a Home em 320 px e no desktop, começando pela navegação e pela legibilidade. Registrar o resultado antes de avançar para a próxima página.

## 28/11/2026 às 20:43 (horário de Brasília) — Acompanhamento por oito etapas

**Conclusão geral: 62,5% (5 de 8 etapas principais validadas, com pesos iguais).**

### Etapas concluídas

- [x] Catálogo, incluindo layout em 320 px, preços e busca.
- [x] Carrinho, incluindo inclusão e remoção de itens, quantidade, contador e total.
- [x] Acessibilidade dos controles testados, incluindo nome do diálogo, foco e navegação por teclado.
- [x] Checkout e pagamentos simulados via PIX, boleto e cartão.
- [x] Confirmação do pedido, com resumo conferido e layout verificado em 320 px com um produto.

### Etapas em andamento

- [ ] Revisão geral do site. Os testes pontuais do catálogo, carrinho, pagamentos e confirmação já foram realizados. A revisão das demais páginas e o teste integrado ainda estão pendentes.

### Checklist de tarefas pendentes

**Revisão geral do site**

- [ ] Revisar a Home, Sobre e Fale Conosco no desktop e em 320 px, conferindo navegação e legibilidade.
- [ ] Conferir os links e o comportamento do formulário de contato.
- [ ] Repetir uma compra demonstrativa do catálogo à confirmação na versão candidata à publicação, incluindo um pedido com mais de um produto.

**Preparação do repositório**

- [ ] Comparar a cópia na nuvem, a versão testada no VS Code e a branch `main` do GitHub.
- [ ] Revisar logs temporários e preparar o README com instruções de execução, tecnologias usadas e explicação sobre os pagamentos demonstrativos.
- [ ] Publicar os registros no GitHub após autorização para commit e push e verificar se o painel no ChatGPT consegue consultar o arquivo atualizado.

**Publicação e apresentação no portfólio**

- [ ] Validar a versão demonstrativa no endereço que será compartilhado.
- [ ] Selecionar capturas e preparar exemplos que expliquem a busca sem resultados e o gerenciamento de foco do carrinho.
- [ ] Preparar uma descrição breve para o portfólio e para propostas no 99Freelas.

### Testes realizados

- Catálogo e carrinho em 320 px. Busca com resultado, sem resultado e após limpar o campo.
- Quantidades, remoção e total do carrinho. Preservação do foco ao recriar botões, inclusive após remover o último produto.
- Navegação por teclado, fechamento pela área externa e retorno ao ícone. Nome do diálogo e rótulos dos botões de quantidade conferidos no DevTools.
- PIX, boleto e cartão em modo demonstrativo, com resumo do pedido e carrinho vazio após a confirmação. Pagamento revisado em 360 e 390 px e caixa de confirmação conferida em 320 px com um produto.

### Problemas identificados

- Contraste insuficiente em textos do catálogo, perda de foco ao recriar itens e erro na tag do botão Remover. Os ajustes foram testados nas sessões anteriores.
- O Live Server chegou a carregar uma versão anterior do script do carrinho. O comportamento foi validado após conferir a versão servida.
- O checkout na nuvem aponta para `a184715` e a `main` remota apontava para `efdcec4` na consulta. O commit remoto contém `produtos.html`, nome usado nos testes, mas a equivalência integral das versões ainda precisa ser validada.

### Histórico de evolução

- O primeiro registro usava 6 de 10 marcos validados (60%).
- A contagem passou para oito etapas por orientação do usuário. A busca agora faz parte de Catálogo, e a revisão dos arquivos e o README foram agrupados em Preparação do repositório. A variação para 62,5% decorre da mudança de critério.

### Onde paramos e próximo passo

Paramos após validar a remoção pelo teclado e o retorno do foco a Fechar no carrinho vazio. O próximo passo é revisar a navegação e a legibilidade da Home em 320 px e no desktop. Registre o teste antes de passar à próxima página.

## 28/11/2026 às 22:31 (horário de Brasília) — Revisão de Fale Conosco

**Conclusão geral: 62,5% (5 de 8 etapas principais validadas).**

### Etapas concluídas

- [x] Catálogo.
- [x] Carrinho.
- [x] Acessibilidade dos controles testados.
- [x] Checkout e pagamentos simulados.
- [x] Confirmação do pedido.

### Etapas em andamento

- [ ] Revisão geral do site. A introdução da página Fale Conosco já está legível em 320 px. O espaçamento acima do formulário e o rodapé com os dados de contato de ponta a ponta foram conferidos na captura do desktop.

### Checklist de tarefas pendentes

- [ ] Aplicar e testar o destaque dos links do cabeçalho de Fale Conosco com mouse e teclado, no desktop e em 320 px.
- [ ] Conferir o rodapé em 320 px e testar a validação e o aviso demonstrativo do formulário.
- [ ] Concluir a revisão da Home, de Sobre e dos links de navegação. Repetir o fluxo completo de compra na versão candidata à publicação.
- [ ] Preparar o repositório e o README. Comparar a cópia de trabalho com a versão testada e com a `main` do GitHub.
- [ ] Validar a versão publicada, preparar a apresentação para o portfólio e confirmar a leitura do registro pelo painel no ChatGPT.

### Testes realizados

- Captura em 320 px confirmou a legibilidade do título e do parágrafo de Fale Conosco e a visibilidade dos rótulos do formulário.
- Captura no desktop confirmou o rodapé de ponta a ponta, com título, e-mail e WhatsApp legíveis.

### Problemas identificados

- O texto claro da introdução perdia contraste sobre o fundo creme. O contraste foi corrigido e conferido em 320 px.
- A seção de contato ficava limitada à largura do formulário. O rodapé foi movido para fora do conteúdo principal e a largura foi conferida no desktop.
- O destaque dos links do cabeçalho ainda precisa ser aplicado e testado. A confirmação do rodapé em 320 px também está pendente.

### Onde paramos e próximo passo

Paramos no ajuste dos links de Fale Conosco. Primeiro, testar o seminegrito e o sublinhado ao passar o mouse e ao navegar com Tab. Depois, conferir o rodapé em 320 px e validar o formulário demonstrativo.

## 28/11/2026 às 22:39 (horário de Brasília) — Encerramento da sessão

**Conclusão geral: 62,5% (5 de 8 etapas principais validadas).**

**Etapas concluídas:** catálogo, carrinho, acessibilidade dos controles revisados, checkout e pagamentos simulados, confirmação do pedido.

**Em andamento:** revisão geral do site, na página Fale Conosco.

**Checklist de tarefas pendentes**

- [ ] Conferir o menu e o rodapé em 320 px e testar a validação e o aviso do formulário demonstrativo.
- [ ] Concluir a revisão das páginas restantes e repetir o fluxo completo de compra.
- [ ] Preparar o repositório e o README.
- [ ] Validar a publicação e preparar a apresentação no portfólio.

**Testes e problemas:** as capturas confirmaram a correção do contraste da introdução em 320 px e do rodapé de largura total no desktop. O usuário aprovou o ajuste proposto de transição suave da cor dos links. A verificação do menu com teclado e em 320 px permanece pendente. As alterações do site feitas no VS Code não aparecem na cópia de trabalho da nuvem.

**Onde paramos e próximo passo:** encerramos no ajuste de cor do cabeçalho de Fale Conosco. Na retomada, conferir o menu e o rodapé em 320 px e validar o formulário demonstrativo.

## 29/11/2026 às 14:09 (horário de Brasília) — Pausa para almoço

**Conclusão geral: 62,5% (5 de 8 etapas principais validadas, com pesos iguais).**

**Etapas concluídas:** catálogo, carrinho, acessibilidade dos controles revisados, checkout e pagamentos simulados, confirmação do pedido.

**Em andamento:** revisão geral do site. A abertura da Home foi concluída na cópia local e tem um registro próprio. [Referências e evolução visual](docs/REFERENCIAS.md#piano-de-cauda-na-abertura-da-home)

### Testes realizados

- Na Home, o usuário concluiu o teste do link do cartão Qualidade e Tradição para Sobre. O rótulo foi encurtado para **Sobre a loja**.
- A captura em 320 px confirmou a navegação de **Explorar instrumentos** para `#instrumentos-destaque`.
- Na página Sobre, o usuário concluiu o teste do conteúdo e de **Ver catálogo**. As capturas confirmaram o espaçamento lateral em 320 px, a centralização no desktop e o foco visível no link.
- O cabeçalho de Sobre foi adicionado na cópia local. O usuário confirmou o teste após ajustar ao seu gosto o destaque da página atual com `aria-current="page"` e o arredondamento do foco.

### Problemas encontrados

- Sobre abriu inicialmente com a página em branco. A estrutura e o conteúdo foram adicionados e testados no Live Server.
- O Live Server deixou de atualizar durante a sessão. O usuário confirmou que voltou a funcionar. A causa específica ficou sem confirmação.
- Os testes visuais foram feitos na cópia do VS Code do usuário. Os arquivos do site dessa cópia ainda precisam ser comparados com a versão que será publicada.

### Checklist de tarefas pendentes

- [ ] Conferir o menu e o rodapé de **Fale Conosco** em 320 px e validar o comportamento do formulário demonstrativo.
- [ ] Fechar a revisão geral com um teste completo de compra.
- [ ] Preparar o repositório e a documentação para publicação.
- [ ] Validar o site publicado e preparar a apresentação no portfólio.

### Onde paramos e próximo passo

Paramos após o teste do destaque da página atual e do foco arredondado no cabeçalho de Sobre. Na retomada, abra `contato.html` em 320 px e confira o menu e o rodapé antes de testar o formulário.

## 29/11/2026 às 15:38 (horário de Brasília) — Pausa no ajuste de Fale Conosco

**Conclusão geral: 62,5% (5 de 8 etapas principais validadas, com pesos iguais).**

**Etapas concluídas:** catálogo, carrinho, acessibilidade dos controles revisados, checkout e pagamentos simulados, confirmação do pedido.

**Em andamento:** revisão geral do site, com foco no cabeçalho mobile de Fale Conosco.

### Testes realizados

- A primeira captura em 320 px mostrou os links em duas linhas e um contorno claro sobre o cabeçalho dourado.
- A captura final em 418 px confirmou os quatro links lado a lado abaixo da marca, e o usuário aprovou o visual. A disposição final e a cor do foco com Tab em 320 px ainda precisam ser verificadas na cópia local.

### Problemas encontrados

- O menu em duas linhas e a cor clara do foco motivaram o ajuste. Foi orientado usar Flexbox para organizar os links em fila e um contorno escuro para dar contraste ao foco.
- As mudanças no site foram feitas pelo usuário no VS Code. A captura final confirma a disposição em 418 px, sem evidência do foco ativo, do rodapé ou do formulário em 320 px.

### Checklist de tarefas pendentes

- [ ] Validar o menu de Fale Conosco em 320 px, incluindo disposição dos links e contorno escuro ao usar Tab.
- [ ] Conferir o rodapé em 320 px e testar o formulário demonstrativo.
- [ ] Fechar a revisão geral com um teste completo de compra.
- [ ] Preparar o repositório e a documentação para publicação.
- [ ] Validar o site publicado e preparar a apresentação no portfólio.

### Onde paramos e próximo passo

Paramos com o layout do cabeçalho de Fale Conosco aprovado em 418 px. Na retomada, abra `contato.html` em 320 px, percorra o menu com Tab e confira se e-mail e WhatsApp cabem no rodapé sem rolagem horizontal. Depois, teste o formulário.

## 29/11/2026 às 20:21 (horário de Brasília) — Pausa de 40 minutos

**Conclusão geral de 62,5%** (5 de 8 etapas principais validadas). Etapas concluídas: catálogo, carrinho, acessibilidade dos controles já revisados, checkout e pagamentos simulados, confirmação do pedido. A revisão geral está em andamento na página Fale Conosco.

A captura do Live Server no desktop mostra o cabeçalho grafite com a onda sonora dourada ao lado de Harmonia Music. O HTML exibido marca Fale Conosco com `aria-current="page"`. A captura do código também mostrou o destino `produto.html` no link Produtos, enquanto o arquivo do catálogo se chama `produtos.html`.

**Na retomada**

- [ ] Comparar o peso atual do nome com `font-weight: 600` em `.contato-marca`. A sugestão ainda precisa de avaliação visual.
- [ ] Confirmar que Produtos abre `produtos.html`.
- [ ] Testar o novo cabeçalho em 320 px. Conferir os quatro links na mesma linha, o traço dourado da página atual e o contorno creme ao navegar com Tab.
- [ ] Conferir o rodapé em 320 px e testar a validação e o aviso do formulário demonstrativo.

## 29/11/2026 às 21:48 (horário de Brasília) — Encerramento da sessão

**Conclusão geral de 62,5% (5 de 8 marcos).** As etapas concluídas abrangem catálogo, carrinho, acessibilidade dos controles revisados, checkout e pagamentos simulados e confirmação do pedido. A revisão geral do site segue em andamento.

### Verificações no Live Server do usuário

- [x] Em 320 px, os quatro links cabem na mesma linha. As capturas mostram o contorno creme do foco em Produtos e o traço dourado centralizado sob Fale Conosco após o ajuste. O traço também foi conferido no desktop.
- [x] O rodapé ocupa toda a largura. Em 320 px, o título cabe em uma linha, o endereço de e-mail aparece ao lado do rótulo e o WhatsApp fica legível na linha seguinte.
- [x] O formulário vazio direciona o foco para Nome e apresenta o aviso de campo obrigatório. Após o preenchimento válido, a mensagem esclarece que o formulário é demonstrativo. No desktop e em 320 px, o aviso dourado aparece inteiro e separado do botão.

### Retomada

- [ ] Abrir Fale Conosco e clicar em Produtos para confirmar que o catálogo abre em `produtos.html`. O HTML mostrado anteriormente apontava para `produto.html`.
- [ ] Prosseguir com a revisão geral e repetir o fluxo completo de compra antes de preparar a publicação.

## 03/12/2026 às 12:48 (horário de Brasília) — Fundo da página Produtos

**Progresso geral de 62,5% (5 de 8 marcos validados).** Os cinco marcos concluídos são catálogo, carrinho, acessibilidade dos controles revisados, checkout com pagamentos simulados e confirmação do pedido. A revisão visual continua em andamento.

- [x] O usuário conferiu a página Produtos no Live Server. A captura no desktop mostra o fundo anterior com vários baixos atrás dos três cartões de piano.
- [x] O usuário escolheu a nova foto em preto e branco para esse fundo. A autoria, o link e os parâmetros de exportação estão no [registro da referência](docs/REFERENCIAS.md#baixos-elétricos-no-fundo-da-página-produtos).
- [ ] **Na retomada** — Exportar a foto aprovada em WebP e substituir a imagem na pasta `img`, mantendo o nome usado pelo CSS.
- [ ] Conferir o recorte e a leitura de “Nossos Instrumentos” no desktop e em 320 px. Depois da publicação, verificar o carregamento no GitHub Pages.

A imagem de fundo no Live Server já aparecia na última captura. A pausa ocorreu após a escolha da nova foto, antes da confirmação da troca ou de testes com ela.

## 03/12/2026 às 18:11 (horário de Brasília) — Fundo de Produtos validado

- [x] O usuário aplicou a foto de baixos elétricos em `produtos.html`.
- [x] As capturas do Live Server mostram o título e a introdução legíveis em 320 px e no desktop. No desktop, os baixos aparecem na área livre à direita dos cartões.
- [x] O usuário abriu a página publicada e confirmou que a foto carregou no GitHub Pages.

A validação conclui o ajuste visual de Produtos dentro da revisão geral. O progresso segue em 5 de 8 marcos (62,5%).

## 03/12/2026 às 22:05 (horário de Brasília) — Fundos de Sobre e Fale Conosco

- [x] **Sobre** — A captura do Live Server mostra a foto horizontal de teclas atrás do cartão. Nos testes, a foto vertical aparecia muito ampliada ou deixava faixas creme nas laterais. O usuário escolheu a foto horizontal e confirmou o ajuste da margem superior para baixar um pouco o cartão.
- [x] **Fale Conosco** — Após observar uma faixa clara à esquerda no desktop, o usuário escolheu uma foto em preto e branco com o microfone à esquerda do formulário. A prévia no Squoosh mostrou WebP de 1600 × 975 px e 16,9 kB com qualidade 75. O usuário aprovou o ajuste final para subir um pouco a foto.
- [ ] **Na retomada** — Abrir as duas páginas em 320 px no Live Server e conferir o recorte das fotos, a legibilidade dos títulos e as bordas do fundo. Depois, verificar os dois fundos no GitHub Pages.

A revisão visual segue em andamento. O progresso geral continua em 62,5% (5 de 8 marcos validados).

## 03/12/2026 às 22:09 (horário de Brasília) — Atualização do progresso por aceite

**Progresso de acompanhamento: 75% (6 de 8 marcos contabilizados).** A pedido do responsável pelo projeto, o acompanhamento passa a contar a revisão geral por aceite antecipado. Os oito marcos conservam pesos iguais. Cinco já têm validação concluída (62,5%); o sexto, revisão geral, recebeu aceite com duas verificações em aberto.

- [ ] Conferir os fundos de Sobre e Fale Conosco em 320 px e no GitHub Pages. A consulta ao CSS publicado a partir deste ambiente retornou HTTP 403 e o resultado visual continua pendente.
- [ ] Concluir uma compra demonstrativa com dois produtos diferentes e conferir quantidades e total até a confirmação.

## 04/12/2026 às 15:49 (horário de Brasília) — Rotina permanente de acompanhamento

**Progresso geral confirmado de 62,5% (5 de 8 marcos).** Catálogo, carrinho, acessibilidade dos controles revisados, checkout e pagamentos simulados e confirmação do pedido têm conclusão registrada. O histórico de 03/12 mantém os 75% por aceite antecipado da revisão geral. Pelo critério solicitado hoje, a revisão segue em andamento até a confirmação das verificações em aberto.

- [x] Rotina de início, pausa e encerramento registrada no `AGENTS.md` da cópia de trabalho na nuvem. A mudança é de documentação. Nesta sessão foram conferidos os registros do projeto, sem novos testes funcionais ou visuais da loja.
- [ ] Sincronização do painel pendente. A cópia inspecionada menciona o painel no ChatGPT e não contém uma integração verificável. A proposta de leitura direta deste arquivo está no `AGENTS.md`.
- [ ] **Retomada** — Abrir `sobre.html` e `contato.html` no Live Server em 320 px e conferir o recorte dos fundos e a leitura dos títulos. Depois, verificar os fundos no GitHub Pages e concluir uma compra demonstrativa com dois produtos diferentes até a confirmação.

## 05/12/2026 às 12:43 (horário de Brasília) — Revisão em 320 px e compra com dois produtos

- [x] No Live Server da nuvem, cópia da `main` em `5b90475`, Chromium em 320 × 746 px. Sobre e Fale Conosco carregaram suas fotos. As capturas mostram títulos legíveis e fundo até as bordas, com largura do documento de 320 px. Em Fale Conosco, o cartão cobre o microfone no recorte mobile, deixando as luzes visíveis.
- [x] Compra simulada com dados fictícios e Pix. O carrinho, o checkout e a confirmação exibiram 2 Pianos Verticais a R$ 24.990,00 e 1 Piano Digital a R$ 7.990,00, total de R$ 57.970,00. Ao voltar à loja e abrir o carrinho, o contador marcou zero e o total foi R$ 0,00.
- [ ] Conferir visualmente as duas páginas publicadas em 320 px. As tentativas de acesso ao GitHub Pages foram bloqueadas pelo proxy da nuvem antes de carregar as páginas. O teste local usou a revisão do GitHub; a cópia do VS Code do usuário não foi inspecionada.

Progresso confirmado de 62,5% (5 de 8 marcos). A revisão geral aguarda a verificação dos fundos no site publicado.

## 05/12/2026 às 13:32 (horário de Brasília) — Conferência do usuário no GitHub Pages

O usuário informou que Sobre carregou e que a falha ficou restrita a Fale Conosco. A página e o WebP estão na main. A causa permanece em investigação. Próximo passo: conferir se o formulário e a URL direta de img/fundocontato.webp abrem no dispositivo do usuário. Progresso confirmado de 62,5% (5 de 8).

## 05/12/2026 às 13:35 (horário de Brasília) — Revisão geral concluída

**Progresso confirmado de 75% (6 de 8 etapas com pesos iguais).** A revisão geral se soma às cinco etapas já validadas. Os dois critérios combinados para este marco foram atendidos.

- [x] Fundos em 320 px. O usuário confirmou Sobre no GitHub Pages. Em Fale Conosco, abriu primeiro o WebP e depois a página publicada em 320 × 700 px. Na captura da página, as luzes da foto aparecem nas laterais do formulário e abaixo dele. O título está legível e o fundo alcança as duas bordas. O cartão cobre o microfone nesse recorte. A verificação resolveu a dúvida sobre o carregamento sem edição de CSS.
- [x] Compra simulada no Live Server da nuvem, conforme o registro das 12:43. Duas unidades de Piano Vertical e uma de Piano Digital totalizaram R$ 57.970,00 até a confirmação. O carrinho ficou vazio após o pedido.
- [ ] Próximo passo da preparação do repositório: comparar as alterações da cópia do VS Code com a versão da `main` usada nos testes. Depois, prosseguir com a preparação para o portfólio.
- [ ] Sincronização do painel pendente. Esta atualização documental está na cópia de trabalho na nuvem.

## 05/12/2026 às 21:07 (horário de Brasília) — Nova tarefa para o catálogo

O usuário pediu para lembrarmos de adicionar mais produtos à loja depois de concluir a apresentação do projeto. Tarefa pendente para uma sessão futura. Nenhum produto foi adicionado nesta atualização. Retomar após finalizar as capturas do README e a apresentação do portfólio.

## 05/12/2026 às 21:15 (horário de Brasília) — Pausa após iniciar as capturas do README

**Progresso geral confirmado: 75% (6 de 8 marcos principais, com pesos iguais).** Nenhum marco adicional foi contado nesta sessão.

- [x] O ajuste do rodapé de Fale Conosco foi enviado para `vnn-coder/harmonia-music`. A captura do GitHub Pages mostra o rodapé preto translúcido com transição suave.
- [x] O usuário publicou a atualização do README, conferiu a prévia renderizada e ajustou a descrição curta do repositório. A página do repositório mostra o commit “Melhora na apresentação do projeto README”, o link do GitHub Pages e a implantação Pages concluída.
- [x] O usuário informou que já tem as capturas de tela e criou a pasta para organizá-las. A imagem anterior mostrou uma pasta chamada `docscapturas` fora do projeto. Foi orientado a usar `docs/capturas` dentro do repositório. Ainda não há confirmação visual de que as capturas estão no caminho correto, foram inseridas no README ou publicadas.
- [ ] Na retomada, confirmar que as capturas Home e Produtos estão em `docs/capturas`, adicionar a seção “Prévia do site” ao README e conferir as imagens na prévia Markdown. Depois, publicar e verificar a página do repositório.
- [ ] Após concluir a apresentação do portfólio, lembrar de adicionar mais produtos ao catálogo, conforme pedido do usuário.
- [ ] A sincronização do painel interativo permanece pendente. O registro atualizado está nesta cópia de trabalho na nuvem.

**Ponto de parada:** o usuário vai jantar. O README e a descrição do repositório estão publicados, e as capturas estão prontas, mas ainda falta confirmar a organização e inclusão delas no README.

**Próximo passo exato:** abrir o Explorador do VS Code e conferir se a pasta `docs/capturas` está dentro do projeto. Colocar nela `home-desktop.png` e `produtos-desktop.png`, então inserir as imagens no README e verificar a prévia.

## 06/12/2026 às 00:21 (horário de Brasília) — Catálogo ampliado e imagens dos produtos

**Progresso geral: 75% (6 de 8 marcos principais validados).** A inclusão dos produtos e o ajuste das imagens são uma ampliação do catálogo em andamento; não alteram a contagem dos marcos principais. A tarefa de apresentação no README e no portfólio havia sido confirmada pelo usuário, mas não foi revalidada nesta sessão.

- [x] O usuário mostrou a página Produtos no Live Server em desktop. O vídeo mostra os cards dos instrumentos e equipamentos renderizados junto aos três pianos originais.
- [x] Foram convertidos para WebP os três arquivos enviados como AVIF: guitarra, microfone com fio e amplificador. Os arquivos convertidos foram entregues ao usuário, que confirmou que já estavam no VS Code.
- [x] Foram preparados na conversa imagens com fundo branco para o microfone condensador e para a guitarra vertical. Depois, o usuário enviou o arquivo do baixo e foi preparada uma versão vertical em fundo branco.
- [ ] O usuário ainda precisa salvar a imagem vertical do baixo na pasta `img` e atualizar o `src` correspondente. Também falta confirmar que as imagens finais da guitarra e do microfone foram colocadas no projeto.
- [ ] O vídeo de desktop mostra a guitarra cortada e o baixo deitado no card. Foi orientado usar `object-fit: contain` nas imagens dos novos cards. A alteração de CSS e o resultado após o ajuste ainda não foram confirmados.
- [ ] Conferir os cards e os recortes em 320 px e no GitHub Pages. A captura enviada só mostra a página local em desktop; nenhum teste de carrinho para os novos itens foi demonstrado.
- [ ] O usuário pediu uma mensagem de commit; foi sugerida `Adiciona produtos e padroniza imagens do catálogo`. Não há confirmação de que commit ou push tenham sido executados.
- [ ] A sincronização do painel interativo continua pendente; a entrada foi registrada nesta cópia de trabalho na nuvem.

**Ponto de parada:** a imagem do baixo foi gerada em retrato com fundo branco e exibida na conversa. O arquivo ainda precisa ser salvo pelo usuário no projeto. As imagens novas no catálogo precisam de ajuste para aparecer inteiras.

**Próximo passo exato:** salvar a imagem vertical do baixo como `img/baixopdt.png` e corrigir o caminho do card; ajustar o encaixe das imagens dos novos cards com `object-fit: contain`; então conferir a página Produtos em 320 px e no desktop no Live Server.

## 06/12/2026 às 01:24 (horário de Brasília) — Painel e comandos do VS Code para revisar

**Progresso geral: 75% (6 de 8 marcos principais).** Esta sessão não confirmou um novo marco; o percentual permanece igual.

- [x] O vídeo enviado (`v14044g50000dc8ui3vog65qp6ddacfg.mp4`, 68 segundos) foi revisto. Ele apresenta recursos do VS Code, incluindo a Paleta de Comandos com `Format Document`, `Toggle Word Wrap`, `Change Theme` e `Git: Commit`, além de edição de várias ocorrências, extensões como GitLens, Error Lens, Remote SSH, Python e Jupyter.
- [ ] Na retomada, revisar esses recursos com o usuário e decidir quais são úteis no fluxo HTML/CSS/JavaScript do Harmonia Music. Não executar `python pipeline.py`: esse comando aparece como demonstração de outro projeto e sua aplicabilidade à loja não foi confirmada.
- [x] Foi preparado nesta cópia de trabalho um painel somente de leitura em `docs/acompanhamento.html`, ligado ao `PROGRESSO.md`, com um link no rodapé de `index.html`.
- [ ] O painel ainda não foi aberto nem verificado no navegador. A página e o link estão na cópia de trabalho da nuvem, branch `work`; a cópia local do usuário mostrou `working tree clean` e `Everything up-to-date` antes desta alteração. Portanto, o painel ainda não foi transferido para a cópia local nem publicado no GitHub Pages.
- [x] `git diff --check` não apontou problemas de whitespace nesta cópia de trabalho. Nenhum teste funcional ou visual do painel foi executado.
- [ ] A sincronização do painel interativo do ChatGPT continua pendente; não havia ChatGPT Space acessível nas consultas anteriores.

**Ponto de parada:** o vídeo foi resumido neste registro para consulta futura. O painel existe somente na cópia de trabalho da nuvem; a cópia local e a versão publicada ainda não o incluem.

**Próximo passo exato:** ao retomar, abrir a Paleta de Comandos do VS Code (`Ctrl+Shift+P`) e revisar com o usuário `Format Document`, `Toggle Word Wrap`, `Change Theme` e `Git: Commit`, decidindo quais experimentar no projeto. Depois, copiar `docs/acompanhamento.html` e o link do rodapé para a cópia local, conferir o painel no Live Server e só então orientar a publicação autorizada.

## 06/12/2026 às 10:08 (horário de Brasília) — Revisão dos recursos do vídeo

**Progresso geral: 75% (6 de 8 marcos principais).** A revisão dos comandos é uma melhoria de fluxo de trabalho e não altera os marcos.

- [x] Revisados os comandos da Paleta de Comandos vistos no vídeo. `Format Document` é útil para formatar HTML, CSS ou JavaScript abertos; `Toggle Word Wrap` muda apenas a visualização das linhas; `Change Theme` altera a aparência do editor; `Git: Commit` cria um commit, então é preciso conferir os arquivos preparados e respeitar a autorização antes de usá-lo.
- [x] A renomeação de símbolos (F2 em linguagens suportadas) e edição de ocorrências foram identificadas como úteis com revisão das referências alteradas.
- [ ] GitLens e Error Lens podem ser avaliadas como extensões opcionais. Python e Jupyter não são necessários para o projeto atual; Remote SSH só seria útil se o fluxo passasse a usar um servidor remoto.
- [x] Confirmado na lista de arquivos desta cópia que não há arquivos `.py`. O comando `python pipeline.py` pertence à demonstração do vídeo e não deve ser usado no Harmonia Music.
- [ ] A revisão foi conceitual; nenhum comando foi executado no VS Code local do usuário. O inventário da área de trabalho remota não tinha VS Code aberto, e esta cópia de trabalho não é a máquina local mostrada nas capturas.
- [ ] O painel `docs/acompanhamento.html` e o link no rodapé de `index.html` continuam apenas nesta cópia de trabalho, branch `work`; falta transferir para a cópia local, abrir no Live Server, revisar e publicar com autorização.

**Testes:** nenhum teste funcional do site foi realizado. `git diff --check` não apontou erros de whitespace nesta cópia de trabalho.

**Ponto de parada:** os recursos do vídeo foram classificados para consulta. As recomendações para o projeto são formatação, quebra visual de linhas e renomeação cuidadosa; o painel ainda não foi testado ou publicado.

**Próximo passo exato:** na próxima sessão com a cópia local aberta, demonstrar `Ctrl+Shift+P` → `Format Document` em um arquivo HTML/CSS/JS e conferir o diff antes de salvar; depois, testar `Toggle Word Wrap`. Só instalar extensões após avaliar necessidade e só usar `Git: Commit` depois de revisar o stage e receber autorização.
