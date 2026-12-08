# Histórico da estilização da página

Este documento registra as mudanças visuais feitas na landing page da Casa da Déia e os pontos importantes para uma futura manutenção.

## Objetivo

Dar à página uma aparência mais profissional e editorial, reduzindo a sensação de componentes padronizados, sem trocar as imagens nem alterar a proposta de brechó e cafeteria.

## Trabalho realizado

### Identidade visual

- Criada uma paleta baseada em tons de papel, café e terracota, com variáveis CSS para facilitar ajustes futuros.
- Refinados tipografia, contraste, espaçamentos, sombras e bordas.
- O cabeçalho passou a combinar o logo com o conteúdo da marca em uma composição horizontal em telas maiores e empilhada em telas menores.
- O título principal, que estava vazio, agora exibe “Casa da Déia”.
- Removido o pulso automático dos botões da loja para deixar a navegação menos distrativa.
- Respeitada a preferência do sistema por movimento reduzido.

### Seções de conteúdo

- A área de curadoria recebeu um tratamento mais fotográfico, com sobreposição escura para melhorar o contraste do texto e bordas assimétricas.
- O bloco “Bem-vindo à nossa casa!” foi reorganizado em uma coluna: título e texto agora aparecem centralizados, um abaixo do outro.
- O texto de boas-vindas recebeu mais destaque com tipografia serifada, tamanho maior e estilo itálico.
- Removido o pequeno traço que aparecia logo abaixo do título de boas-vindas. A divisória inferior do bloco foi mantida.
- Os cartões do carrossel receberam proporções, tipografia, bordas e sombras mais editoriais. As imagens e o conteúdo dos cartões foram preservados.
- As setas dos carrosséis foram posicionadas sobre os cartões em telas maiores e voltam para abaixo do conteúdo em telas menores.
- A área de vídeos e o rodapé foram ajustados para combinar com a nova paleta, incluindo cores adequadas ao tema escuro.

### Responsividade e acessibilidade

- Em telas menores, o cabeçalho e os cartões passam a usar composição empilhada.
- Ajustados tamanhos de texto, espaçamentos, imagens e controles dos carrosséis para dispositivos móveis.
- O título da marca agora está presente como conteúdo real no `<h1>`, em vez de um elemento vazio.
- Mantidos os textos alternativos das imagens, links, controles e estrutura existente.

## Arquivos envolvidos

- [`index.html`](./index.html): preenchimento do título principal “Casa da Déia”.
- [`style/style.css`](./style/style.css): paleta, composição visual, cartões, carrosséis, boas-vindas, rodapé e tema escuro.
- [`style/responsivo.css`](./style/responsivo.css): ajustes para telas menores.

Não foram alteradas as imagens, os destinos dos links nem a lógica JavaScript dos carrosséis e do tema.

## Validações feitas

- `git diff --check` executado sem erros.
- Revisão visual da página no navegador em tamanhos desktop e mobile.
- Verificado que os carrosséis avançam e que o botão de tema alterna entre claro e escuro.
- Confirmado que o texto de boas-vindas fica abaixo do título e centralizado.

## Referência para futuras alterações

- Para ajustar alinhamento, tamanho ou aparência da boas-vindas, procure `.welcome-section` e `.welcome-lead` em `style/style.css`; as regras mobile ficam em `style/responsivo.css`.
- Para alterar o visual dos cartões, procure `.card-featured`, `.card-content` e `.card-img-wrapper` em `style/style.css`.
- As cores principais estão definidas em `:root` no início de `style/style.css`; as variáveis do tema escuro ficam em `html[data-theme="dark"]`.
