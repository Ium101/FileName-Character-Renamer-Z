# Filename Character Renamer Z

![Python Version](https://img.shields.io/badge/python-3.6+-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg)

---

<div align="center">
<img width="1222" height="735" alt="screenshot_dark_ptbr" src="https://github.com/user-attachments/assets/d8590016-815a-4ddb-8cbd-59fa8bf9702b" />
<img width="1222" height="735" alt="screenshot_light_en" src="https://github.com/user-attachments/assets/2640496c-53c6-47f8-b641-d46c0ebdb50d" />
</div>

---

## 📖 Language | Idioma

- [English](#english)
- [Português (Brasil)](#português-brasil)

---

<a name="english"></a>
## 🇺🇸 English

### What it does

A simple GUI tool to clean up filenames in bulk: remove or swap characters, fix Dolphin/KDE copy artefacts, or add missing extensions. It **only renames files**, never touches their contents.

### Features

- Remove any text from filenames (letters, numbers, symbols, spaces)
- Swap that text for something else (example: `_` → space)
- Fix Dolphin/KDE duplicate artefacts: `photo (1).png (1)` → `photo (1).png`
- Add an extension to files that don't have one
- Case-sensitive or case-insensitive matching
- History dropdowns (▼) for the characters, swap text and extension boxes
- Recent folders/files dropdown on the path bar
- Work on a whole folder or a single file, with a preview before renaming
- Warns you before anything that would change an existing file extension
- Never overwrites: if the name already exists, it numbers it, such as `file (2).png`
- Light and dark themes
- English and Brazilian Portuguese interface
- Remembers your settings between sessions

### Requirements

- Python 3.6+
- tkinter (bundled with Python on Windows; on Linux: `sudo apt-get install python3-tk` or `sudo pacman -S tk`)
- Pillow (used for the icon; the build scripts try to install it)

### Running from source

**Windows:**
```bash
python filename-character-renamer-z.py
```

**Linux / macOS:**
```bash
python3 filename-character-renamer-z.py
```

### Installing / building

**Windows:**
```bash
build.bat
```
Builds `Filename_Character_Renamer_Z.exe` in the project folder and creates Desktop and Start Menu shortcuts.

**Linux:**
```bash
chmod +x build.sh
./build.sh
```
No executable is built. It installs the icon and creates menu and Desktop shortcuts that run the `.py` directly, so keep the folder where it is (or run `build.sh` again after moving it).

### How to use

1. Pick what to do:
   - **Remove:** type the text in **Character(s) to remove/swap**
   - **Swap:** also check **Swap instead of remove** and type the replacement
   - **Fix Dolphin artefacts:** check **Fix Dolphin/KDE duplicate artefacts**
   - **Add extension:** check **Add extension to files that have no extension** and type it
2. Click **Select Folder** or **Select File**, or type a path and press Enter
3. Review the preview list
4. Click **RENAME FILES** and confirm

The text is matched as one piece: `[]` removes `[]` when the two characters are together, not every `[` and `]`.

> **Note:** with the Dolphin or extension option checked, the characters box is greyed out, but its text **is still applied**. Empty the box before checking either option if you don't want that.

### Safety

- The tool only uses `os.rename()`; file contents are never read or modified
- Duplicate names get `(2)`, `(3)`, etc. instead of overwriting
- You get a warning before an existing extension is changed
- The preview is refreshed and a final confirmation is shown before any rename

### FAQ

**Can I undo?**
No automatic undo. Make a backup first.

**Does it scan subfolders?**
No, only files directly inside the selected folder.

**Where are settings and history saved?**
In an `.ini` file next to the program: `filename_character_renamer_z_windows.ini` on Windows, `filename_character_renamer_z_linux.ini` elsewhere.

**Will it corrupt my files?**
No. `os.rename()` only changes the filesystem entry.

---

<a name="português-brasil"></a>
## 🇧🇷 Português (Brasil)

### O que faz

Uma ferramenta gráfica simples para limpar nomes de arquivos em massa: remove ou troca caracteres, corrige artefatos de cópia do Dolphin/KDE ou adiciona extensões que faltam. Ela **apenas renomeia arquivos**, nunca toca no conteúdo deles.

### Recursos

- Remove qualquer texto dos nomes de arquivo (letras, números, símbolos, espaços)
- Troca esse texto por outro (exemplo: `_` → espaço)
- Corrige artefatos duplicados do Dolphin/KDE: `foto (1).png (1)` → `foto (1).png`
- Adiciona extensão a arquivos que não têm nenhuma
- Correspondência com ou sem diferenciação de maiúsculas
- Menus de histórico (▼) nos campos de caracteres, texto de troca e extensão
- Menu de pastas/arquivos recentes na barra de caminho
- Funciona com uma pasta inteira ou um único arquivo, com pré-visualização
- Avisa antes de qualquer operação que alteraria uma extensão existente
- Nunca sobrescreve: se o nome já existe, numera, como `arquivo (2).png`
- Temas claro e escuro
- Interface em inglês e português brasileiro
- Lembra suas configurações entre sessões

### Requisitos

- Python 3.6+
- tkinter (incluso no Python para Windows; no Linux: `sudo apt-get install python3-tk` ou `sudo pacman -S tk`)
- Pillow (usado no ícone; os scripts de build tentam instalar)

### Executando pelo código-fonte

**Windows:**
```bash
python filename-character-renamer-z.py
```

**Linux / macOS:**
```bash
python3 filename-character-renamer-z.py
```

### Instalação / compilação

**Windows:**
```bash
build.bat
```
Gera `Filename_Character_Renamer_Z.exe` na pasta do projeto e cria atalhos na Área de Trabalho e no Menu Iniciar.

**Linux:**
```bash
chmod +x build.sh
./build.sh
```
Nenhum executável é gerado. O script instala o ícone e cria atalhos no menu e na Área de Trabalho que rodam o `.py` diretamente, então mantenha a pasta no lugar (ou rode o `build.sh` novamente depois de movê-la).

### Como usar

1. Escolha o que fazer:
   - **Remover:** digite o texto em **Caractere(s) a remover/trocar**
   - **Trocar:** marque também **Trocar ao invés de remover** e digite o substituto
   - **Corrigir artefatos do Dolphin:** marque **Corrigir artefatos duplicados do Dolphin/KDE**
   - **Adicionar extensão:** marque **Adicionar extensão a arquivos sem extensão** e digite-a
2. Clique em **Selecionar Pasta** ou **Selecionar Arquivo**, ou digite um caminho e pressione Enter
3. Revise a lista de pré-visualização
4. Clique em **RENOMEAR ARQUIVOS** e confirme

O texto é procurado como um bloco só: `[]` remove `[]` quando os dois caracteres estão juntos, não todo `[` e `]`.

> **Atenção:** com a opção do Dolphin ou de extensão marcada, o campo de caracteres fica cinza, mas o texto dele **continua sendo aplicado**. Esvazie o campo antes de marcar uma dessas opções se não quiser isso.

### Segurança

- A ferramenta usa apenas `os.rename()`; o conteúdo dos arquivos nunca é lido ou modificado
- Nomes duplicados recebem `(2)`, `(3)` etc. em vez de sobrescrever
- Você recebe um aviso antes de uma extensão existente ser alterada
- A pré-visualização é atualizada e há uma confirmação final antes de renomear

### Perguntas Frequentes

**Posso desfazer?**
Não há desfazer automático. Faça backup primeiro.

**Varre subpastas?**
Não, apenas os arquivos diretamente dentro da pasta selecionada.

**Onde ficam as configurações e o histórico?**
Em um arquivo `.ini` ao lado do programa: `filename_character_renamer_z_windows.ini` no Windows, `filename_character_renamer_z_linux.ini` nos demais.

**Vai corromper meus arquivos?**
Não. `os.rename()` apenas altera a entrada no sistema de arquivos.
