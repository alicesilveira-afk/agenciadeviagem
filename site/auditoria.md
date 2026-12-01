# Auditoria e refinamento

## Ciclo 1 — Identidade e sistema visual

- **Critério:** preservar a marca CVC e aplicar a linguagem de interface do design system fornecido sem reproduzir a identidade da Airbnb.
- **Refinamento:** logotipo CVC local, amarelo nos destaques, tela clara, tipografia compacta com fontes de sistema, cartões arredondados, sombras leves e foco visível. As fotos são reais, licenciadas e identificadas como ilustrativas; os créditos e fontes estão em [creditos.md](./creditos.md).
- **Verificação:** páginas renderizadas no navegador integrado; imagens locais decodificadas sem falhas.

## Ciclo 2 — Navegação e responsividade

- **Critério:** verificar menu, teclado, navegação e largura em telas compactas e desktop.
- **Refinamento:** menu móvel com `aria-expanded`/`aria-controls`, fechamento por Escape e clique fora, além de bloqueio de rolagem enquanto aberto.
- **Verificação:** viewport de 390 × 844 px — menu abriu e fechou por Escape, a rolagem foi liberada ao fechar e não houve overflow horizontal. As oito páginas também foram verificadas em 768 × 900 px (tablet) e 1280 × 900 px (desktop), sem overflow ou H1 ausente/duplicado.

## Ciclo 3 — Conteúdo e funcionalidades

- **Critério:** conferir rotas, destinos filtráveis, validação do formulário, consistência dos dados e estados sem ofertas confirmadas.
- **Refinamento:** ofertas e pacotes não exibem preços, datas nem disponibilidade fictícios; os horários são indicados como pendentes de confirmação. O formulário gera uma mensagem revisável no WhatsApp e não simula reserva ou envio concluído.
- **Verificação:** oito páginas obrigatórias e página 404 carregadas, cada uma com título, H1 e navegação; zero links internos ou fragmentos ausentes, imagens quebradas ou erros de execução. Filtro nacional exibiu quatro destinos, busca por “joão” exibiu um, estado vazio apareceu para busca sem correspondência e “Todos” restaurou oito. Formulário vazio foi bloqueado e o envio preenchido produziu o link WhatsApp esperado usando uma rota de teste interceptada, sem contatar a unidade.

## Limitações para publicação

- Não há integração com catálogo, inventário, reservas, pagamentos ou sistema de ofertas; preços, disponibilidade e condições devem ser confirmados com a unidade.
- Horários informados nos materiais precisam de confirmação antes de publicação.
- A disponibilidade local das categorias de serviços deve ser confirmada diretamente com a unidade.
- O formulário abre o WhatsApp para revisão e envio pelo visitante; não encaminha nem armazena dados no site.

## Auditoria A2 — verificação complementar

**Resultado:** aprovado para o escopo estático, com as limitações comerciais já registradas nesta auditoria.

- O projeto foi conferido nas nove páginas HTML existentes: oito páginas obrigatórias e a página `404.html`.
- Todas as páginas carregadas possuem exatamente um H1 e um título válido.
- Não foram encontrados links internos locais, fragmentos ou referências locais ausentes.
- Os testes em navegador não encontraram rolagem horizontal em `390 × 844`, `768 × 900` ou `1280 × 900 px`.
- O menu móvel abriu, fechou por Escape e removeu o bloqueio de rolagem do corpo da página.
- O filtro de destinos mostrou quatro destinos nacionais, uma correspondência para “joão” e o estado vazio para uma busca inexistente.
- Os formulários vazios permaneceram bloqueados pela validação nativa.
- Os estados informam a natureza consultiva do site e não apresentam reservas, preços ou disponibilidade como confirmados.
