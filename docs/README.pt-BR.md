# textual-editor

[English](../README.md) | **Português (Brasil)**

Um construtor visual de interfaces, de arrastar e soltar, para o [Textual](https://github.com/Textualize/textual),
no espírito do construtor de GUI do Swing (NetBeans Matisse): escolha widgets em uma paleta, arraste-os para a
tela, mova e redimensione com o mouse, edite as propriedades e exporte um app Textual executável.

![O editor, com uma tela de login sendo desenhada](images/editor.png)

## Recursos

- **Paleta de widgets**: contêineres (`Container`, `Vertical`, `Horizontal`, `Grid`, views com rolagem,
  `Center`, `Middle`), widgets básicos (`Label`, `Static`, `Button`, `Markdown`, `Digits`, `Rule`,
  `Placeholder`), entradas (`Input`, `TextArea`, `Checkbox`, `RadioButton`, `Switch`, `Select`),
  widgets de exibição (`ProgressBar`, `Sparkline`, `LoadingIndicator`, `Header`, `Footer`) e mídia
  (`Image`, `Video`).
- **Arrastar e soltar**:
  - arraste da paleta para o canvas (ou dê duplo clique / aperte enter para adicionar ao contêiner selecionado);
  - arraste widgets para movê-los;
  - arraste o canto inferior direito para redimensionar;
  - solte um widget sobre um contêiner para colocá-lo dentro, ou arraste-o para fora de novo.
- **Layout livre** (como o layout absoluto / "free design" do Swing): na tela, os widgets ficam exatamente onde
  você os solta (`position: absolute` + `offset`). Os contêineres organizam seus filhos com o próprio layout
  (vertical, horizontal, grid), e soltar entre filhos insere naquele ponto.
- **Painel de propriedades**: propriedades do widget (rótulo, texto, variante, placeholder, opções, …), id,
  título da borda e tooltip, além de estilos: offset, dock, tamanho, margin, padding, layout, grid,
  alinhamento, cores (inclusive variáveis de tema como `$primary`), `background-image`, borda,
  outline, alinhamento e estilo do texto, opacidade e visibilidade. Cada valor é validado como CSS do Textual
  antes de ser aplicado.
- **Código ao vivo**: a aba *Code* mostra o app Python gerado enquanto você desenha.
- **Preview** (<kbd>F5</kbd>): executa o design como uma tela real e interativa.
- **Exportar** (<kbd>Ctrl+E</kbd>): grava um app `.py` independente.
- **Salvar / abrir** designs em JSON (<kbd>Ctrl+S</kbd> / <kbd>Ctrl+O</kbd>), **desfazer / refazer**
  (<kbd>Ctrl+Z</kbd> / <kbd>Ctrl+Y</kbd>), duplicar (<kbd>Ctrl+D</kbd>), excluir
  (<kbd>Delete</kbd>), mover com as setas e redimensionar com <kbd>Shift</kbd>+setas.

| Código gerado | Preview |
|---|---|
| ![Aba Code](images/code.png) | ![Preview](images/preview.png) |

## Instalação

O textual-editor usa [um fork do Textual](https://github.com/batatinhafcbatatinha-pixel/textual)
que adiciona os widgets nativos `Image` / `Video` e `background-image` (gráficos Sixel, sem cintilação).

```bash
pip install "textual-editor @ git+https://github.com/batatinhafcbatatinha-pixel/textual-editor.git"
textual-editor                      # start with an empty design
textual-editor examples/login.json  # open a design
```

Ou a partir de um clone:

```bash
git clone https://github.com/batatinhafcbatatinha-pixel/textual-editor.git
cd textual-editor
python -m venv .venv
.venv/Scripts/pip install -e ".[dev]"     # Windows (use .venv/bin/pip on Linux / macOS)
python -m textual_editor examples/login.json
```

Recomenda-se um terminal largo (cerca de 150 colunas), para que a paleta, o canvas e as propriedades caibam
lado a lado. O canvas rola se o design for maior que o espaço disponível.

## Usando o editor

| Ação | Como |
|---|---|
| Adicionar um widget | Arraste da paleta, ou dê duplo clique / aperte <kbd>Enter</kbd> nele |
| Selecionar | Clique no canvas, ou na árvore *Structure*; <kbd>Esc</kbd> seleciona o pai |
| Mover | Arraste (layout livre), ou use as setas; dentro de um contêiner, as setas reordenam |
| Redimensionar | Arraste o canto inferior direito, ou <kbd>Shift</kbd>+setas |
| Colocar dentro de um contêiner | Solte-o sobre o contêiner |
| Editar propriedades | Digite no painel *Properties* (aplicado enquanto você digita; valores inválidos aparecem em vermelho) |
| Tamanho do design, título, nome da classe | Selecione a *Screen* (clique em uma parte vazia do canvas) |
| Preview | <kbd>F5</kbd> (<kbd>Esc</kbd> para voltar) |
| Salvar / Abrir / Exportar | <kbd>Ctrl+S</kbd> / <kbd>Ctrl+O</kbd> / <kbd>Ctrl+E</kbd> |
| Desfazer / Refazer | <kbd>Ctrl+Z</kbd> / <kbd>Ctrl+Y</kbd> |

Os widgets no canvas são widgets reais do Textual, mas ficam inertes durante o design: os cliques vão para o
editor (um botão não é pressionado, um input não recebe foco). A tela do editor redireciona os eventos do mouse
sobre o design para o canvas.

## O código gerado

Cada widget recebe um id, suas propriedades viram argumentos do construtor e seus estilos viram uma regra CSS.
Para o exemplo de login:

```python
class LoginApp(App):
    TITLE = 'Login'
    CSS = """
    #vertical1 {
        position: absolute;
        offset: 13 2;
        width: 44;
        border: round $accent;
        ...
    }
    """

    def compose(self) -> ComposeResult:
        yield Header(id='header1', show_clock=True)
        vertical1 = Vertical(id='vertical1')
        vertical1.border_title = 'Sign in'
        with vertical1:
            yield Label('Welcome back', id='label1')
            yield Input(id='input1', placeholder='Username')
            ...
```

## Arquivos de design

Os designs são salvos como JSON: uma árvore de nós, cada um com um `type` de widget, um `id`, `props`
(argumentos do construtor e atributos) e `styles` (declarações CSS). Veja
[`examples/login.json`](../examples/login.json).

## Estrutura do projeto

| Módulo | Responsabilidade |
|---|---|
| `model.py` | O documento de design (árvore de nós, ids, movimentações, JSON) |
| `catalog.py` | Os widgets da paleta: argumentos do construtor e propriedades editáveis |
| `styles.py` | As propriedades CSS editáveis e a validação |
| `codegen.py` | Design → app Python executável |
| `builder.py` | Design → widgets ao vivo (para o canvas e o preview) |
| `canvas.py` | O canvas: hit testing, seleção, mover, redimensionar, soltar |
| `panels.py` | Paleta, árvore de estrutura, painel de propriedades |
| `screens.py` | Diálogo de arquivos e preview |
| `app.py` | O app do editor: estado, desfazer / refazer, arquivos |

## Testes

```bash
pytest
```

Os testes cobrem o modelo e a geração de código (o app gerado é executado e verificado) e conduzem o editor com
arrastos de mouse simulados: soltar da paleta, mover, redimensionar, trocar de pai, editar propriedades,
desfazer / refazer, ações de teclado, salvar, carregar e preview.
