# User Manual | Manual do Usuário

## 📖 Language | Idioma

- [English](#english)
- [Português (Brasil)](#português-brasil)

---

<a name="english"></a>
## 🇺🇸 English

### Installation

**Run from source (all platforms):**

Windows:
```bash
python filename-character-renamer-z.py
```

Linux / macOS:
```bash
python3 filename-character-renamer-z.py
```

**Windows executable and shortcuts:** run `build.bat`. It builds `Filename_Character_Renamer_Z.exe` in the project folder and creates Desktop and Start Menu shortcuts.

**Linux shortcuts:**
```bash
chmod +x build.sh
./build.sh
```
This creates menu and Desktop shortcuts that run the `.py` directly (no executable is built). If you move the folder, run it again.

---

### The options

| Option | What it does |
|--------|--------------|
| **Character(s) to remove/swap** | Removes this text from filenames |
| **Swap instead of remove** | Replaces that text with what you type here |
| **Fix Dolphin/KDE duplicate artefacts** | Removes the trailing ` (N)` after the extension |
| **Add extension to files that have no extension** | Appends the extension you type |

The Dolphin and extension options can't be checked at the same time. Either one greys out the characters box, swap option and case-sensitivity option.

> **Note:** the greyed-out characters text **is still applied** (and so is the swap, if it was checked). To run only the Dolphin fix or only add an extension, empty the characters box first.

---

### Remove text

1. Leave the Dolphin and extension checkboxes **unchecked**
2. Type the text in **Character(s) to remove/swap**
3. Set **Case-sensitive matching** as needed
4. Click **Select Folder** or **Select File**
5. Check the preview: `old name  ->  new name`
6. Click **RENAME FILES** and confirm

The text is matched as one piece, in that exact order.

| Text | Before | After |
|------|--------|-------|
| `[]` | `photo[].jpg` | `photo.jpg` |
| `_draft` | `report_draft.pdf` | `report.pdf` |
| `(copy)` | `file(copy).txt` | `file.txt` |

`[]` does **not** change `photo[1].jpg`, because `[` and `]` are not together there.

---

### Swap text

1. Type the text to find in **Character(s) to remove/swap**
2. Check **Swap instead of remove**
3. Type the replacement (spaces count). Left empty, the text is just removed
4. Review the preview and rename

Example: swapping `_` for a space turns `my_summer_photo.jpg` into `my summer photo.jpg`.

---

### Fix Dolphin/KDE duplicate artefacts

Dolphin sometimes adds ` (1)` after the extension when copying, which stops other programs from recognising the file type.

| Before | After |
|--------|-------|
| `photo (1).png (1)` | `photo (1).png` |
| `document (2).pdf (3)` | `document (2).pdf` |

---

### Add extension

1. Check **Add extension to files that have no extension**
2. Type the extension (`.png` or `png`)
3. Select a folder or file and rename

Files that already have an extension don't get another one.

---

### History dropdowns

The characters, swap text and extension boxes each have a **▼** button (the Down arrow key also opens it).

- Click a saved value to put it back in the box; the preview updates
- A value is saved only after a successful rename that actually used it
- Each list keeps the 15 most recent, newest first
- Spaces are shown as `␣`
- **Clear history** empties that list only
- The button is greyed out when its box is

---

### Paths and recent items

- Use **Select Folder** / **Select File**, or type or paste a path and press Enter
- The **▼** next to the path lists the 15 most recent folders and files
- **Rescan** refreshes the preview, for example after files change on disk

---

### Duplicate handling

If the new name already exists, the tool numbers it instead of overwriting: `photo (2).png`, then `photo (3).png`, and so on.

---

### Extension change warning

If removing or swapping text would change an existing extension (example: removing `jp` from `photo.jpg` gives `photo.g`), a warning lists the affected files and you can cancel.

---

### Theme, language and saved settings

The two buttons in the top-right corner switch between light and dark themes and between English and Brazilian Portuguese. Your settings, typed values and history are saved in an `.ini` file next to the program.

---

### Troubleshooting

**No files appear in the list**
- Check the text and the case-sensitivity option
- Make sure you selected the right folder

**"New filename would be empty"**
- The text you're removing is the whole filename; use a more specific one

**"Permission denied"**
- Close programs that have the files open
- On Linux/macOS, check permissions with `ls -la`
- On Windows, try running as administrator

---

<a name="português-brasil"></a>
## 🇧🇷 Português (Brasil)

### Instalação

**Executar pelo código-fonte (todas as plataformas):**

Windows:
```bash
python filename-character-renamer-z.py
```

Linux / macOS:
```bash
python3 filename-character-renamer-z.py
```

**Executável e atalhos no Windows:** rode o `build.bat`. Ele gera `Filename_Character_Renamer_Z.exe` na pasta do projeto e cria atalhos na Área de Trabalho e no Menu Iniciar.

**Atalhos no Linux:**
```bash
chmod +x build.sh
./build.sh
```
Cria atalhos no menu e na Área de Trabalho que rodam o `.py` diretamente (nenhum executável é gerado). Se mover a pasta, rode novamente.

---

### As opções

| Opção | O que faz |
|-------|-----------|
| **Caractere(s) a remover/trocar** | Remove esse texto dos nomes |
| **Trocar ao invés de remover** | Substitui o texto pelo que você digitar aqui |
| **Corrigir artefatos duplicados do Dolphin/KDE** | Remove o ` (N)` que sobra depois da extensão |
| **Adicionar extensão a arquivos sem extensão** | Acrescenta a extensão digitada |

As opções do Dolphin e de extensão não podem ser marcadas juntas. Qualquer uma delas deixa cinza o campo de caracteres, a opção de troca e a de maiúsculas.

> **Atenção:** o texto do campo de caracteres em cinza **continua sendo aplicado** (e a troca também, se estava marcada). Para rodar só a correção do Dolphin ou só adicionar extensão, esvazie o campo de caracteres antes.

---

### Remover texto

1. Deixe as opções do Dolphin e de extensão **desmarcadas**
2. Digite o texto em **Caractere(s) a remover/trocar**
3. Ajuste a **Correspondência com diferenciação de maiúsculas**
4. Clique em **Selecionar Pasta** ou **Selecionar Arquivo**
5. Confira a pré-visualização: `nome antigo  ->  nome novo`
6. Clique em **RENOMEAR ARQUIVOS** e confirme

O texto é procurado como um bloco só, exatamente naquela ordem.

| Texto | Antes | Depois |
|-------|-------|--------|
| `[]` | `foto[].jpg` | `foto.jpg` |
| `_rascunho` | `relatorio_rascunho.pdf` | `relatorio.pdf` |
| `(copia)` | `arquivo(copia).txt` | `arquivo.txt` |

`[]` **não** altera `foto[1].jpg`, porque `[` e `]` não estão juntos ali.

---

### Trocar texto

1. Digite o texto a procurar em **Caractere(s) a remover/trocar**
2. Marque **Trocar ao invés de remover**
3. Digite o substituto (espaços contam). Se ficar vazio, o texto é apenas removido
4. Revise a pré-visualização e renomeie

Exemplo: trocar `_` por um espaço transforma `minha_foto_de_verao.jpg` em `minha foto de verao.jpg`.

---

### Corrigir artefatos duplicados do Dolphin/KDE

O Dolphin às vezes adiciona ` (1)` depois da extensão ao copiar, o que impede outros programas de reconhecer o tipo do arquivo.

| Antes | Depois |
|-------|--------|
| `foto (1).png (1)` | `foto (1).png` |
| `documento (2).pdf (3)` | `documento (2).pdf` |

---

### Adicionar extensão

1. Marque **Adicionar extensão a arquivos sem extensão**
2. Digite a extensão (`.png` ou `png`)
3. Selecione uma pasta ou arquivo e renomeie

Arquivos que já têm extensão não recebem outra.

---

### Menus de histórico

Os campos de caracteres, texto de troca e extensão têm um botão **▼** (a seta para baixo do teclado também abre).

- Clique num valor salvo para colocá-lo no campo; a pré-visualização é atualizada
- Um valor só é salvo depois de uma renomeação bem-sucedida que realmente o usou
- Cada lista guarda os 15 mais recentes, do mais novo ao mais antigo
- Espaços aparecem como `␣`
- **Limpar histórico** esvazia só aquela lista
- O botão fica cinza quando o campo dele está cinza

---

### Caminhos e itens recentes

- Use **Selecionar Pasta** / **Selecionar Arquivo**, ou digite ou cole um caminho e pressione Enter
- O **▼** ao lado do caminho lista as 15 pastas e arquivos mais recentes
- **Reescanear** atualiza a pré-visualização, por exemplo quando os arquivos mudam no disco

---

### Tratamento de duplicatas

Se o nome novo já existe, a ferramenta numera em vez de sobrescrever: `foto (2).png`, depois `foto (3).png`, e assim por diante.

---

### Aviso de alteração de extensão

Se remover ou trocar um texto for alterar uma extensão existente (exemplo: remover `jp` de `foto.jpg` gera `foto.g`), um aviso lista os arquivos afetados e você pode cancelar.

---

### Tema, idioma e configurações salvas

Os dois botões no canto superior direito alternam entre os temas claro e escuro e entre inglês e português brasileiro. Suas configurações, valores digitados e histórico são salvos em um arquivo `.ini` ao lado do programa.

---

### Solução de Problemas

**Nenhum arquivo aparece na lista**
- Confira o texto e a opção de maiúsculas
- Veja se selecionou a pasta certa

**"Novo nome ficaria vazio"**
- O texto removido é o nome inteiro do arquivo; use um mais específico

**"Permissão negada"**
- Feche programas que estejam com os arquivos abertos
- No Linux/macOS, verifique as permissões com `ls -la`
- No Windows, tente executar como administrador

---

<div align="center">

**Important | Importante:** This tool ONLY renames files. It does NOT modify file contents.

Esta ferramenta APENAS renomeia arquivos. NÃO modifica o conteúdo dos arquivos.

*Made by Ium101 | Feito por Ium101*

</div>
