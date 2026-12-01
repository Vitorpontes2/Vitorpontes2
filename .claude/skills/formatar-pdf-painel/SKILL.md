---
name: formatar-pdf-painel
description: Formata o PDF exportado pelos botões "Exportar PDF" das abas Consumo de álcool e Nomes IBGE do painel_dados_world_cargo.html, na identidade visual da World Cargo, e troca o tema do PDF (padrão ou sazonal: Natal, aniversário da empresa, Ano-Novo etc.). Use quando o usuário pedir para ajustar o layout, cabeçalho, rodapé, margens ou quebras de página do PDF do painel, ou para aplicar ou remover um tema comemorativo. Não use para mudar os dados ou os gráficos da tela.
---

# Formatar o PDF do painel

O PDF de cada aba sai de `window.print()` sobre a própria página. Toda a aparência da impressão fica num **único bloco** de `painel_dados_world_cargo.html`, delimitado pelo comentário `/* PDF-THEME */` (CSS `@media print` e, se houver, o JS que monta cabeçalho e rodapé de impressão).

**Regra principal: edite só dentro do bloco `/* PDF-THEME */`.** Não mexa em layout de tela, dados (`RAW`, `WORLD`), lógica dos gráficos nem nas bibliotecas embutidas. Antes de editar, localize o bloco com Grep (`PDF-THEME`) e leia só aquele trecho, porque o arquivo tem ~650 KB. Se o bloco não existir, pare e avise o usuário: o botão de exportar ainda não foi implementado.

Para a identidade visual (cores, logo, fontes), siga também a skill `identidade-visual-world-cargo`. Este arquivo resume o que vale para o PDF do painel.

## Layout padrão (A4)

| Elemento | Especificação |
|---|---|
| Página | `@page { size: A4 landscape; margin: 32mm 20mm 22mm; }`. Paisagem, porque o mapa e o gráfico de linhas são largos. Retrato é aceitável para a aba de nomes. |
| Cabeçalho (todas as páginas) | Logo principal em SVG inline, 26 mm, à esquerda. À direita, o título da aba em Poppins Medium 7,5 pt, caixa alta, `#54179E`. Logo abaixo, a linha de rota verde `#BBDF47` na largura útil. |
| Bloco de título (1ª página) | H1: "Consumo de álcool no mundo" ou "Nomes no Brasil". Embaixo, linha com **data de geração** (`dd/mm/aaaa hh:mm`, gerada no clique) e os filtros ativos (tipo de bebida ou nomes comparados). |
| Fonte dos dados | Ao final do conteúdo, em 7 pt cinza `#7A7A7A`. Álcool: "Fonte: FiveThirtyEight / OMS (drinks.csv)". Nomes: "Fonte: IBGE, Censo 2010 (servicodados.ibge.gov.br)". Use as chaves `srcAlc` e equivalentes do `I18N`, não texto fixo. |
| Rodapé | Filete `#DADADA` 0,5 pt e duas linhas de 6,5 pt em cinza. Linha 1: `World Cargo - Logistica Internacional LTDA · CNPJ 67.714.667/0001-27`. Linha 2: `Rua Pedro Morganti, 57 – Vila Mariana – São Paulo/SP · (11) 2127-1700 · worldcargo.com.br`. Número da página à direita, roxo, SemiBold. |
| Ocultar na impressão | Abas, botões (`zin`/`zout`/`zrst`, exportar, comparar, limpar), campo de busca, sugestões, tooltip (`#tip`) e a outra aba. |
| Quebras de página | `break-inside: avoid` em cards de KPI, mapa, ranking, lista de correlação, scatter e gráfico de linhas. Álcool: página 1 com KPIs e mapa, página 2 com Top 10 e correlação. Nomes: uma página. |
| Cores | `print-color-adjust: exact` (e `-webkit-`) no `body`, para os fundos roxos e as escalas do mapa saírem no PDF. |

Como `@page` não imprime HTML em todas as páginas, faça cabeçalho e rodapé com elementos `position: fixed` visíveis só em `@media print`, e reserve espaço para eles nas margens da `@page`.

## Temas

Os valores visuais ficam em variáveis CSS no início do bloco `/* PDF-THEME */`. Trocar de tema significa trocar só esse conjunto de variáveis e, opcionalmente, o ornamento e a mensagem. Nunca reescreva o layout para criar um tema.

### Tema padrão (`wc-padrao`)

```css
/* PDF-THEME */
@media print {
  :root {
    --pdf-tema: "wc-padrao";
    --pdf-primaria: #54179E;     /* títulos, nº de página, cabeçalho de tabela */
    --pdf-secundaria: #8338EC;   /* H2, destaques */
    --pdf-grafismo: #BBDF47;     /* linha de rota */
    --pdf-fundo: #FFFFFF;
    --pdf-texto: #333333;
    --pdf-nota: #7A7A7A;
    --pdf-ornamento: none;       /* imagem/SVG data URI no canto do cabeçalho */
    --pdf-mensagem: "";          /* frase opcional sob o título */
  }
  /* ...regras de layout usando só var(--pdf-*) ... */
}
```

### Modelo de tema sazonal

Copie [temas/_modelo.css](temas/_modelo.css), preencha os valores e substitua o bloco `:root` do tema padrão. Regras de um tema sazonal:

- A logo e o rodapé institucional não mudam. Use sempre a logo oficial, sem recolorir.
- A cor primária continua sendo o roxo `#54179E`. O tema muda a cor secundária, o grafismo, o ornamento e a mensagem.
- O ornamento é um SVG pequeno inline (data URI, ≤ 30 mm, no canto superior direito ou ao lado da linha de rota), nunca uma imagem externa, para o arquivo continuar offline.
- A mensagem tem no máximo uma linha, em Poppins Medium, na cor secundária, sob o H1.
- Mantenha o contraste: nada de verde ou lima como texto sobre branco.

Temas prontos em `temas/`: `natal.css` e `aniversario-empresa.css`. Para criar outro (Ano-Novo, Dia das Mães etc.), copie o modelo com o nome da data.

### Como trocar o tema

1. Pergunte ao usuário qual tema e a mensagem desejada, se ela não foi dada.
2. Localize `/* PDF-THEME */` no HTML e substitua só o bloco `:root { ... }` pelo conteúdo do arquivo de `temas/`.
3. Para voltar ao normal, recoloque o bloco do tema padrão acima.

## Conferência

Abra o HTML no navegador embutido, clique em "Exportar PDF" em cada aba (ou emule a mídia de impressão) e verifique: cabeçalho e rodapé em todas as páginas, data de geração preenchida, filtros corretos, mapa e gráficos inteiros (sem corte entre páginas), cores impressas e nenhum controle de tela aparecendo.
