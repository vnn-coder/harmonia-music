# Referências e evolução visual do Harmonia Music

O registro reúne fontes, propostas, decisões e resultados de adaptações. A prioridade é construir uma identidade própria para a loja de instrumentos, com a paleta preta, cinza-escura, clara e dourada já usada no projeto. O checklist geral acompanha as próximas ações por etapa. [PROGRESSO.md](../PROGRESSO.md)

## Estrutura atual do projeto

A análise inicial usou a cópia na nuvem em `a184715` e a estrutura da `main` no GitHub em `212e63d`. O catálogo aparece como `produto.html` na cópia antiga e como `produtos.html` na `main`. Confirme a versão em uso antes de indicar arquivos, editar ou testar.

| Área | Estrutura e pontos a preservar |
| --- | --- |
| Home | `index.html` reúne cabeçalho, apresentação da loja, instrumentos em destaque e rodapé. A revisão pode aproveitar a hierarquia e o espaçamento já usados no catálogo. |
| Catálogo e carrinho | `produtos.html` e `script.js` reúnem cards, busca e carrinho. Preserve a filtragem, os estados vazio e sem resultados, as quantidades, o total e a navegação pelo teclado. |
| Checkout | `checkout.html`, `pagamento.html` e `confirmacao.html` têm scripts próprios. O carrinho e o resumo passam pelo `localStorage`. Preserve a jornada demonstrativa de PIX, boleto e cartão e o resumo final. |
| Contato e Sobre | `contato.html` e `sobre.html` são páginas próprias. O formulário de contato é demonstrativo. Uma revisão de navegação deve conferir os links e o foco do teclado. |
| Estilos e imagens | `style.css` é compartilhado e `img/` reúne os arquivos de imagem. Reutilize estilos quando o padrão for comum a várias páginas e verifique o alcance dos seletores antes de ajustar um componente. |

## Fontes iniciais

As propostas abaixo são hipóteses de adaptação para orientar a primeira análise de cada fonte. Prioridade, impacto e complexidade são estimativas iniciais. A análise detalhada será feita sobre uma página, captura ou componente específico antes de apresentar a proposta para aprovação.

| Origem | Foco da referência | Proposta inicial para o Harmonia Music | Categoria | Prioridade | Complexidade | Impacto esperado | Compatibilidade | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Steinway & Sons](https://www.steinway.com/) | Sofisticação na apresentação de pianos e na fotografia editorial. | Revisar a hierarquia da abertura e dos instrumentos em destaque usando imagens próprias e dourado pontual. | Visual | Média | Média | Dar mais destaque ao instrumento e melhorar a leitura da Home. | Alta. A Home já tem uma seção de instrumentos em destaque. Verificar peso e recorte das imagens em 320 px. | Em análise |
| [Bang & Olufsen](https://www.bang-olufsen.com/) | Espaçamento, contraste e apresentação premium de produtos. | Avaliar onde o catálogo se beneficia de mais espaço entre imagem, nome, preço e ação principal. | Visual | Média | Média | Facilitar a leitura dos cards e reforçar a identidade da loja. | Alta com os cards atuais. Em telas estreitas, testar se o espaçamento mantém a ação fácil de alcançar. | Em análise |
| [Sweetwater](https://www.sweetwater.com/) | Organização comercial do catálogo e recursos de busca. | Avaliar a organização do catálogo e a visibilidade da busca existente. Considerar categorias quando houver variedade suficiente de produtos. | Navegação | Média | Média | Ajudar a encontrar instrumentos em um catálogo maior. | Parcial. A busca atual é por nome. Novos filtros exigiriam dados adicionais e testes do estado sem resultados. | Em análise |
| [Roland Brasil](https://www.roland.com/br/) | Apresentação de produtos e de características técnicas. | Avaliar como mostrar informações comparáveis dos instrumentos, usando apenas especificações verificadas. | Experiência do usuário | Média | Média | Ajudar a comparar produtos antes de adicionar ao carrinho. | Parcial. Os cards atuais têm título, imagem, descrição e preço. Primeiro é preciso definir quais dados existem para cada item. | Em análise |
| [Apple Store Brasil](https://www.apple.com/br/store) | Hierarquia enxuta, consistência de cartões e fluidez entre seções. | Revisar títulos, espaçamentos e ações principais da Home e do catálogo com os componentes existentes. | Visual | Média | Baixa | Tornar o caminho até o catálogo mais claro. | Alta com HTML e CSS atuais. Verificar se os ajustes preservam a ordem de leitura e do foco. | Em análise |
| [Behance](https://www.behance.net/) | Plataforma de descoberta de estudos de caso e sistemas visuais. | Buscar um estudo de caso para comparar organização de títulos, imagens e fichas de produto. | Visual | Baixa | Baixa | Ampliar as opções de composição quando houver uma demanda definida. | A confirmar com o projeto específico selecionado e seus recursos. | Em análise |
| [Dribbble](https://dribbble.com/) | Plataforma de descoberta de componentes e estados de interface. | Buscar exemplos de estado sem resultados ou carrinho vazio para comparar com as mensagens que já existem. | Experiência do usuário | Baixa | Baixa | Melhorar a orientação ao usuário em estados vazios. | Alta para ajustes de mensagem e CSS. Validar o foco e o comportamento da busca e do carrinho. | Em análise |
| [Awwwards](https://www.awwwards.com/) | Plataforma de descoberta de experiências e interações. | Selecionar uma interação curta que ajude a indicar uma ação ou mudança de estado. | Animação | Baixa | Média | Dar retorno visual a uma ação de forma discreta. | Condicionada a desempenho, navegação por teclado e respeito a `prefers-reduced-motion`. | Em análise |

## Fluxo de trabalho

1. **Registrar a origem.** Salvar o link, o nome da página ou componente, uma descrição da referência e, quando houver, a captura ou outro material fornecido. Se já houver uma entrada equivalente, complementar a existente.
2. **Analisar a referência.** Descrever design, layout, funcionalidades e experiência do usuário com evidências do que foi observado. Identificar quais elementos podem resolver um problema do Harmonia Music e comparar com a estrutura atual.
3. **Propor uma adaptação.** Explicar o objetivo, a adaptação à identidade própria, os componentes que podem ser reutilizados, os arquivos possivelmente afetados, as dependências, os conflitos e os critérios de aceitação. Considerar as funcionalidades existentes, que só devem mudar quando necessário e com autorização.
4. **Pedir aprovação.** Atualizar o status para **Aguardando aprovação** ao apresentar a proposta. Registrar o escopo aprovado, as condições ou o motivo do descarte.
5. **Implementar e validar.** Após aprovação, trabalhar uma etapa por vez. Aplicar mudanças no escopo aprovado e conferir desktop, tablet e celular, incluindo 320 px. Testar contraste, navegação pelo teclado, foco, desempenho e os fluxos afetados. Informar arquivos alterados, resultados e limitações. Usar **Implementada** após a validação.
6. **Manter o acompanhamento.** Neste arquivo ficam a análise, a classificação, as decisões, o histórico de status e as evidências. No checklist do [PROGRESSO.md](../PROGRESSO.md), vincular apenas a próxima ação verificável ao marco em andamento. O percentual geral continua baseado em marcos validados.

## Modelo para a primeira proposta específica

Use um título que identifique a fonte e o componente. Se uma fonte inspirar mais de uma ideia, registre cada proposta separadamente para que sua decisão e seu status possam evoluir de forma independente.

- **Origem e evidência** — URL ou arquivo, página ou componente e data da análise.
- **Descrição** — design, layout, funcionalidades e experiência observada.
- **Aplicação proposta** — objetivo, relação com a identidade do projeto, comparação com a implementação atual e componentes ou arquivos envolvidos.
- **Classificação** — categoria (visual, funcional, navegação, animação ou experiência do usuário), prioridade (alta, média ou baixa), complexidade (baixa, média ou alta), impacto esperado e compatibilidade.
- **Riscos e validação** — conflitos, efeito no carregamento, pontos de responsividade e acessibilidade, manutenção e testes de regressão.
- **Status e decisão** — em análise, aguardando aprovação, aprovada, em desenvolvimento, implementada ou descartada. Registrar data, escopo decidido e motivo quando esclarecido.
- **Resultado** — arquivos modificados, testes executados, evidências e limitações.

## Piano de Cauda na abertura da Home

- **Origem e evidência** — Em 29/11/2026, a Home europeia mostrou chamadas de modelos com imagem, título curto e link para aprofundar a descoberta. A análise consultou o conteúdo da página. [Steinway & Sons](https://eu.steinway.com/en)
- **Comparação com o projeto** — A Home da `main` (`212e63d`) abre com três cartões institucionais. O primeiro já convida a conhecer os instrumentos, mas usa um botão sem destino definido no HTML. O catálogo já apresenta o Piano de Cauda e usa `img/pianoanuncio1.jpg`.
- **Proposta** — Transformar apenas o primeiro cartão da Home em uma abertura com título, descrição curta, foto do Piano de Cauda já usada no catálogo e link **Ver catálogo** para `produtos.html`. Usar fundo escuro com texto claro e dourado pontual. No desktop, colocar texto e foto lado a lado. No celular, empilhar texto, ação e foto. Preservar os outros dois cartões e a seção de instrumentos em destaque.
- **Classificação** — Visual, prioridade média, complexidade baixa, compatibilidade alta com a arquitetura atual. O impacto esperado é tornar mais clara a primeira ação da Home e conectar a apresentação ao catálogo.
- **Conflitos e validação** — Usar seletores específicos para a abertura para preservar o layout dos outros cartões. Confirmar o destino do link na versão utilizada, pois a cópia antiga usa `produto.html`. Conferir contraste, foco visível, ordem de leitura, imagem sem cortes problemáticos e ausência de rolagem horizontal em 320 px, tablet e desktop. Reutilizar uma única imagem local e verificar seu carregamento.
- **Decisão** — Proposta aprovada em 29/11/2026. O escopo envolve a abertura da Home em `index.html` e os estilos correspondentes em `style.css`.
- **Status** — Implementada na cópia local do usuário, com teste concluído por confirmação no chat.
- **Resultado** — Alterações em `index.html` e `style.css` feitas pelo usuário no VS Code. A primeira captura mostrou a foto e o foco no link. O usuário confirmou a correção da hierarquia HTML e depois a conclusão do teste. O roteiro verificava legibilidade, layout responsivo e ativação do link `produtos.html` pelo teclado no Live Server. A confirmação se refere à cópia local.

## Baixos elétricos no fundo da página Produtos

Em 03/12/2026, o usuário aprovou a foto horizontal de Stephen Niemeier com vários baixos elétricos pendurados lado a lado. O baixo é um dos instrumentos da seção de destaques. Os contornos dos instrumentos dão textura às áreas livres do catálogo e os tons de cinza combinam com o creme, o preto e o dourado da loja. [Foto no Pexels](https://www.pexels.com/photo/8-electric-guitars-hanged-on-brown-steel-bar-65718/)

- **Classificação** — Referência visual aprovada, de prioridade média e complexidade baixa. A foto pode ocupar o mesmo fundo já usado em `produtos.html`.
- **Adaptação** — Exportar em WebP com 1600 px de largura, proporção original e qualidade 75 como ponto de partida. Substituir o arquivo de fundo preservando o nome usado no CSS e a opacidade já ajustada.
- **Status** — Implementada. As capturas do Live Server em 320 px e no desktop mostram os baixos reconhecíveis e a introdução legível. O usuário confirmou o carregamento da foto no GitHub Pages em 03/12/2026.
