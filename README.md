# Portal de Serviços Internos — Betina

Portal estático que centraliza o acesso aos sistemas internos da Betina Soluções em Limpeza.

## Publicação

| Item | Valor |
|---|---|
| Endereço publicado | https://tmr6583.github.io/Portal/ |
| Hospedagem | GitHub Pages |
| Branch publicada | `5.0` (pasta raiz) |
| Versão atual | `v5.2.0` ([release](https://github.com/tmr6583/Portal/releases/tag/v5.2.0)) |
| Publicação | Automática a cada push na branch `5.0` |

O domínio `https://betinalimpeza.com.br` é outro site, hospedado em VPS, e não é alterado por este repositório. Os links dos cards apontam para ele.

## Objetivo

- Oferecer um ponto único de entrada para os serviços internos.
- Reduzir erros de navegação com links oficiais e padronizados.
- Manter uma interface simples, rápida e de baixa manutenção.

## Estrutura do repositório

| Arquivo | Função |
|---|---|
| `index.html` | Página inteira: HTML, CSS inline e cards dos serviços. Não há JavaScript. |
| `Logo_Azul.webp` | Logo do cabeçalho e favicon da página. |
| `Logo_Azul.jpg` | Versão JPG do logo, mantida como cópia de referência. |
| `.assetsignore` | Lista de arquivos que não devem ser publicados (Git, Wrangler, editor e este README). |
| `README.md` | Esta documentação. |
| `.gitattributes` | Configuração de final de linha do Git. |

Não há etapa de build, dependências locais, testes automatizados nem pipeline de CI/CD no repositório.

## Dependências externas

Carregadas diretamente pelo navegador a partir de `index.html`:

- **Google Fonts**: fonte Inter (pesos 300 a 700).
- **Font Awesome 6.5.0** (cdnjs): ícones dos cards.

## Serviços publicados no portal

Todos os links usam o domínio `https://betinalimpeza.com.br`.

1. **Cobranças** (card com destaque amarelo)
   - URL: `https://betinalimpeza.com.br/atrasados`
   - Função: acompanhamento de pedidos em atraso.
   - Ícone: `fa-money-bill-wave`

2. **Envio de Performance de Vendas**
   - URL: `https://betinalimpeza.com.br/performance`
   - Função: consolidação e envio periódico de dados mensais de venda.
   - Ícone: `fa-chart-line`

3. **Gerador de Encartes**
   - URL: `https://betinalimpeza.com.br/gerador/`
   - Função: criação de encartes promocionais com geração de imagem.
   - Ícone: `fa-images`

4. **Premiador** (card com destaque amarelo)
   - URL: `https://betinalimpeza.com.br/premiador`
   - Função: cálculo de comissões, premiações e vales para a equipe de vendas.
   - Ícone: `fa-trophy`

5. **Catálogo** (card com múltiplos links)
   - Não é um link único. O card é um `<div>`, porque um `<a>` não pode conter outros links. Cada catálogo aparece como um botão em formato de pílula dentro do card:
     - Geral: `https://betinalimpeza.com.br/catalogo/`
     - Adriana: `https://betinalimpeza.com.br/catalogo/adriana`
     - Simone: `https://betinalimpeza.com.br/catalogo/simone`
     - Silvana: `https://betinalimpeza.com.br/catalogo/silvana`
     - Maria Eduarda: `https://betinalimpeza.com.br/catalogo/mariaeduarda`
   - Ícone: `fa-book-open`

6. **Indicadores**
   - URL: `https://pinkelk408.grafana.net/public-dashboards/2a3c14aedffa4dbbab0239a928ce292e?theme=light`
   - Função: gráficos e indicadores de acompanhamento (Grafana).
   - Ícone: `fa-chart-column`

7. **Prospector**
   - URL: `https://betinalimpeza.com.br/prospector/` (hospedado no betinavps desde 11-12-2026)
   - Função: prospecção B2B (empresas da região, contatos e prioridade A a D). Exige login do Prospector.
   - Ícone: `fa-magnifying-glass-location`

## Cabeçalho

- O logo no topo da página é um link para `https://betinalimpeza.com.br/`.
- O subtítulo "Portal de Serviços Internos" é apenas texto.
- O cabeçalho e os cards possuem layout compacto para acomodar a seção de contatos na mesma visualização.

## Contatos

Abaixo da grade de serviços, o portal exibe a seção **Contatos** com a tabela de **Telefonia, WhatsApp e E-mails** (links `tel:` e `mailto:` para Silvana, Adriana, Duda, Simone, Sérgio, Geral e Thiago).

## Layout e responsividade

Os cards ficam em uma grade definida na classe `.grid` de `index.html`:

| Largura da tela | Colunas |
|---|---|
| Acima de 1300px | 7 (todos os cards na mesma linha) |
| 1101px a 1300px | 4 |
| 601px a 1100px | 3 |
| 381px a 600px | 2 |
| Até 380px | 1 |

A largura útil do conteúdo é de no máximo 1600px (`main { max-width: 1600px }`).

Entre 1101px e 1300px a grade usa 4 colunas, para os cards não ficarem estreitos demais.

## Uso

- Acesse https://tmr6583.github.io/Portal/ em um navegador moderno, ou abra `index.html` localmente.
- Clique no cartão do serviço desejado para ser redirecionado.
- No Catálogo, clique no botão do catálogo desejado (Geral ou de cada vendedora).

## Padrões de manutenção

- Editar somente `index.html` para ajustes de cards e layout.
- Manter URLs em HTTPS e evitar links `localhost` no portal publicado.
- Alterar somente o cartão necessário para não impactar os outros serviços.
- Cores, bordas e sombras são definidas como variáveis em `:root`. Para ajustar a paleta, altere essas variáveis.
- Ao publicar, valide cada link manualmente. Os endereços atuais de Performance e Premiador não usam a rota `/login` e foram confirmados como funcionando.
- Para publicar uma alteração, faça commit e push na branch `5.0`. O GitHub Pages atualiza o site sozinho. Para uma nova versão, crie uma tag (por exemplo `v5.0.1`) e um release.
- O repositório é público. Não versione senhas, tokens, chaves de API nem IPs internos.

## Como adicionar um novo cartão

Para um cartão com link único:

1. Localize a `<div class="grid">` em `index.html`.
2. Duplique um bloco `<a class="card">...</a>` existente.
3. Atualize `href`, ícone, nome e descrição.
4. Ajuste o número de colunas de `.grid` (hoje 7 em telas largas) e confira o resultado nas larguras de 1300px, 1100px, 600px e 380px.
5. Valide a navegação clicando no novo cartão e nos demais.

Para um cartão com vários links:

1. Use `<div class="card">`, e não `<a>`.
2. Coloque os links dentro de `<div class="card-links">`, usando `<a class="card-link">` para cada um.

## Histórico de versões

- `v5.2.0`: card Prospector agora aponta para o servidor do betinavps (`/prospector/`, no ar desde 11-12-2026). Sem mudança de layout.
- `v5.1.0`: card Prospector (`/prospector/`), grade de 7 colunas (4 entre 1101px e 1300px).
- `v5.0.0`: Catálogo, layout de 5 colunas, logo com link, links atualizados para `betinalimpeza.com.br` e publicação no GitHub Pages.

## Pontos em aberto

- Nenhum pendente de publicação. A versão anterior deste README citava `/opt/betina/index.html` como caminho de deploy. Esse caminho não se aplica à publicação atual (GitHub Pages) e não foi verificado no servidor de `betinalimpeza.com.br`.
