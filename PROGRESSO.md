# Progresso do Harmonia Music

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
