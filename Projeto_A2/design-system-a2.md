# Design System A2 — CVC PB – Sousa

## Status e escopo

Especificação aprovada para implementação visual na cópia A1, por autorização explícita. Este documento não é um manual oficial de marca CVC nem substitui um eventual guia oficial. A implementação não reproduz nenhuma das referências integralmente.

O arquivo chamado `design_system5.html` tem como título interno “Gemini 3 Animation Guide — Monotone V2 Design System” e demonstra uma interface escura de animações. O documento `design-system.md` já existente descreve outra referência, “Hyer Aviation”. A identidade CVC e a estrutura real do site devem ter prioridade; as duas referências são apenas fontes de ideias e não devem ser combinadas literalmente.

## Princípios

- Manter uma interface predominantemente clara, acolhedora e legível.
- Preservar o azul-marinho, o amarelo, o branco e os neutros já usados no site.
- Reutilizar os componentes e as variáveis existentes antes de criar novos padrões.
- Dar preferência a imagens locais, carregamento eficiente, CSS simples e JavaScript sem dependências adicionais.
- Não inventar conteúdo comercial, avaliações, preços, disponibilidade, marca ou funcionalidades.
- Usar efeitos visuais somente quando ajudarem a compreender conteúdo ou interação.

## Cores

Os valores abaixo partem de cores já encontradas nos estilos do projeto. `--brand-yellow` consolida `#ffca05`, escolhido pelo usuário e já usado na página inicial; o valor global anterior `#ffdb00` será substituído. Essa escolha não certifica nenhuma das cores como valor oficial do manual CVC.

| Token proposto | Valor | Uso |
|---|---|---|
| `--color-navy` | `#06275d` | Azul-marinho institucional já usado no hero da página inicial e em fundos de destaque. |
| `--color-navy-deep` | `#021d53` | Sobreposições de imagem e fundos escuros, sempre com texto claro. |
| `--color-blue-secondary` | `#123b72` | Ícones e pequenos destaques já presentes nos componentes. |
| `--brand-yellow` | `#ffca05` | Ações primárias, detalhes e destaques, com texto escuro. |
| `--brand-yellow-hover` | `#f5ca00` | Estado hover de ações amarelas; não usar como texto sobre branco. |
| `--canvas` | `#ffffff` | Fundo principal das páginas. |
| `--surface` | `#f7f7f7` | Seções secundárias, painéis e rodapé. |
| `--surface-hover` | `#f2f2f2` | Hover leve em superfícies neutras. |
| `--surface-warm` | `#fffbed` | Painéis de atenção leves já existentes. |
| `--border-warm` | `#efd565` | Borda de destaque em painéis informativos. |
| `--ink` | `#222222` | Texto principal e ícones em fundo claro. |
| `--muted` | `#6c6c6c` | Texto secundário em fundo claro. |
| `--muted-soft` | `#8c8c8c` | Uso decorativo ou texto grande; evitar em texto pequeno sobre branco. |
| `--line` | `#dddddd` | Bordas e divisores discretos. |
| `--status-success` | `#26704a` | Mensagens de sucesso; combinar com texto e ícone. |
| `--status-warning` | `#6c5a14` | Mensagens de atenção sobre fundo `#fffbed`. |
| `--status-error` | `#8b1d1d` | Erros de validação, sempre descritos em texto. |

### Contraste

Contrastes calculados para as combinações principais: `#06275d` sobre branco, **14,42:1**; branco sobre `#06275d`, **14,42:1**; `#222222` sobre `#ffca05`, **10,38:1**; `#6c6c6c` sobre branco, **5,25:1**; `#6c5a14` sobre `#fffbed`, **6,52:1**; `#8b1d1d` sobre branco, **9,17:1**; e `#26704a` sobre branco, **6,00:1**. Essas combinações atendem WCAG AA para texto normal.

`#8c8c8c` sobre branco tem contraste **3,36:1** e não deve ser usado para texto normal. Estados não podem depender somente da cor: incluir rótulo, texto explicativo e, quando apropriado, ícone. Recalcular qualquer combinação nova antes de adotá-la.

## Tipografia

- Não há arquivos de fontes locais no projeto. A pilha atual cita Airbnb Cereal e Circular, mas não garante que estejam instaladas.
- Manter uma pilha de sistema, sem adicionar uma fonte remota nesta etapa: `-apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`.
- Texto corrido: 15–16 px, peso 400, line-height entre 1,5 e 1,6.
- Texto auxiliar: mínimo recomendado de 12 px e contraste suficiente; rótulos curtos em caixa alta podem permanecer em 11 px. Não usar `--muted-soft` em corpo pequeno sobre branco.
- Lead: 16–18 px, line-height aproximado de 1,5.
- H1: fluido com `clamp()`, aproximadamente 36–54 px em páginas internas; títulos da página inicial podem preservar sua escala atual, limitada pela largura disponível.
- H2: 26–36 px no desktop e cerca de 28 px em telas pequenas.
- H3: 17–19 px, line-height entre 1,2 e 1,3.
- Manter hierarquia sem títulos excessivamente compactos, palavras muito grandes ou tracking extremo.

## Layout e espaçamento

- Largura máxima do conteúdo: 1160 px, já definida por `--content-width`.
- Margens laterais: 24 px no desktop, 20 px em tablet e 18 px em celular, preservando os breakpoints atuais.
- Manter os breakpoints globais existentes: 1080 px, 900 px e 640 px. A página inicial pode manter os breakpoints específicos já existentes se necessário.
- Espaçamento vertical de seção: aproximadamente 76 px no desktop e 54 px em celular.
- Usar grids de 2–4 colunas conforme conteúdo e espaço; reduzir para uma coluna em celular quando a leitura exigir.
- Cabeçalho: manter o menu móvel acionado abaixo de 900 px e considerar sua altura ao posicionar âncoras e conteúdo.
- Evitar rolagem horizontal; imagens e grids devem poder encolher dentro do contêiner.

## Componentes

### Cabeçalho e navegação

Manter o cabeçalho claro e compartilhado, com logo local, links legíveis e CTA amarelo com texto escuro. Preservar estado da página atual, foco visível, `aria-expanded`, fechamento por Escape e comportamento móvel já implementado. O efeito de transparência/desfoque deve ficar restrito ao cabeçalho quando sobreposto a uma imagem, com fundo de fallback opaco.

### Rodapé

Manter o rodapé neutro claro com navegação e canais existentes. Não adotar o “footer terminal” escuro da referência Hyer nem acrescentar informações comerciais não confirmadas.

### Botões e links

- Botão primário amarelo, texto escuro, altura mínima de 48 px e formato pílula, seguindo o padrão existente.
- Botão secundário neutro ou contornado conforme o fundo; garantir contraste também no hover.
- Manter transições curtas de cor e deslocamento pequeno; não aplicar brilho contínuo.
- Links de texto permanecem identificáveis sem depender apenas de cor.

### Cartões

Cartões de destino, serviço e pacote podem preservar raio de 20 px, borda fina e sombra discreta já usados. Hover deve ser sutil; não usar sombras fortes, rotação 3D, contorno animado ou efeito flashlight.

### Formulários

Manter labels associados, controles com altura mínima de 48 px, validação nativa quando adequada, foco visível e mensagens de estado textuais. Erros devem identificar o campo e explicar como corrigir. Não apresentar um envio como concluído sem integração real.

## Imagens

- Continuar usando assets locais existentes; não distorcer proporções.
- Usar `object-fit: cover` em áreas de foto e definir o recorte de acordo com o sujeito, não apenas com o layout.
- Hero pode usar área ampla próxima a 16:10; cartões podem usar 4:3 ou proporção uniforme dentro de uma grade.
- Carregar a imagem principal visível inicialmente com prioridade normal/alta conforme a página; usar `loading="lazy"` abaixo da dobra.
- Fornecer alt descritivo para imagens informativas; alt vazio para imagens puramente decorativas.
- Criar variantes responsivas somente se forem produzidas e mantidas como assets reais. Evitar base64 volumoso ou fontes externas sem justificativa.
- Fotos de clientes só podem aparecer com autorização de uso explícita.

## Efeitos e movimento

| Efeito da referência | Regra A2 |
|---|---|
| Revelação por rolagem | Pode ser usada em grupos pequenos, com fade e deslocamento curto, acionada uma vez por `IntersectionObserver`. Conteúdo deve continuar acessível sem JavaScript. |
| Blur de 10 px e entrada de 30 px | Reduzir substancialmente ou evitar; não atrasar leitura nem esconder conteúdo. |
| Glassmorphism | Opcional e restrito a cabeçalho ou controles sobre foto, com contraste e fallback sólido. |
| Border Beam, shimmer e gradientes animados | Não usar em componentes de rotina. |
| Marquee e ciclos automáticos | Não usar para conteúdo informativo ou avaliações. |
| Flashlight/mouse tracking | Não usar; é dependente de mouse e não acrescenta função em celular. |
| Navegação de slides em tela cheia | Não usar nas páginas institucionais. |

Qualquer movimento não essencial deve ser desativado ou reduzido em `prefers-reduced-motion: reduce`. Evitar múltiplos observadores e loops contínuos; desconectar ou deixar de observar elementos após a animação pontual.

## Acessibilidade e responsividade

- Conservar link “Pular para o conteúdo”, semântica correta, labels e navegação por teclado.
- Manter foco visível em links, botões, campos e opções de avaliação.
- Cumprir contraste WCAG AA para texto normal (4,5:1) e grande (3:1).
- Não usar apenas cor para indicar seleção, erro, sucesso ou estado atual.
- Botões e controles devem ter alvo confortável, com altura mínima de 44–48 px.
- A 900 px, usar navegação móvel com suporte a teclado; em largura até 640 px, empilhar conteúdo, manter gutters e reduzir espaços sem apertar leitura.
- Verificar pelo menos 390 × 844 px, 768 × 900 px e 1280 × 900 px em navegador antes de declarar responsividade validada.

## Exemplo de tokens propostos

```css
:root {
  --canvas: #ffffff;
  --ink: #222222;
  --muted: #6c6c6c;
  --muted-soft: #8c8c8c;
  --line: #dddddd;
  --surface: #f7f7f7;
  --surface-hover: #f2f2f2;
  --surface-warm: #fffbed;
  --border-warm: #efd565;
  --color-navy: #06275d;
  --color-navy-deep: #021d53;
  --color-blue-secondary: #123b72;
  --brand-yellow: #ffca05;
  --brand-yellow-hover: #f5ca00;
  --status-success: #26704a;
  --status-warning: #6c5a14;
  --status-error: #8b1d1d;
  --content-width: 1160px;
  --radius-sm: 10px;
  --radius-card: 20px;
  --radius-pill: 999px;
}
```

Os tokens foram aplicados ao CSS global e aos estilos da página inicial.

## Plano de implementação e verificação

1. Consolidar tokens em `site.css`, preservando a identidade clara e as cores existentes do projeto. **Concluído.**
2. Aplicar tokens aos estilos compartilhados e à página inicial. **Concluído.**
3. Preservar a documentação Hyer existente sem alterá-la; esta implementação segue a identidade CVC e esta especificação A2. **Concluído.**
4. Manter as animações existentes sob `prefers-reduced-motion` e os formulários sem promessa de armazenamento ou publicação automática. **Verificado nas páginas testadas.**
5. Testar links, formulários, teclado, contraste e responsividade em navegador; registrar limitações reais. **Parcialmente concluído; detalhes abaixo.**

## Implementação aplicada e validação

- `site.css`: tokens de cor e estados, fonte de sistema, amarelo global `#ffca05`, tons quentes reutilizáveis, contraste de textos auxiliares e grade móvel das avaliações.
- `assets/css/homepage.css`: página inicial passou a consumir os tokens compartilhados para azul-marinho, amarelo e texto dos botões.
- Nenhuma biblioteca, fonte remota, conteúdo comercial ou integração foi adicionada. O JavaScript de navegação e formulários foi preservado.
- O formulário de experiências continua preparando uma mensagem revisável no WhatsApp; não armazena relatos nem declara publicação concluída.

Verificações feitas no navegador local:

- Página inicial e página de experiências abertas em 390 × 844, 768 × 900 e 1280 × 900 px; não houve rolagem horizontal visual.
- A imagem principal de experiências carregou; o menu móvel abriu e fechou com Escape.
- O formulário de experiências vazio continuou bloqueado pela validação nativa.
- `prefers-reduced-motion: reduce` reduziu transições e animações para `0.01ms`.
- Não foram observados erros JavaScript nas duas páginas verificadas.
- `git diff --check` não reportou erros de whitespace.

A auditoria complementar cobriu todas as páginas HTML, os links locais, os estados principais de destinos e formulários e os viewports definidos. A conferência de contraste de cada par de cores e a validação em diferentes motores de navegador permanecem como verificações adicionais antes da publicação externa.

## Decisões e limitações

- `#ffca05` é o amarelo principal de interface aprovado pelo usuário; nenhum dos valores foi verificado contra um manual oficial CVC.
- A documentação “Hyer Aviation” foi preservada sem alterações.
- Não foram adicionadas bibliotecas, fontes remotas ou recursos de backend; não havia necessidade demonstrada.
