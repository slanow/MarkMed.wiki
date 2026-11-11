# Pastas e Configuração Inicial (Modo Oculto / Pendrive)

No primeiro início, o **MarkMed** pergunta se você deseja criar automaticamente duas pastas **ocultas** para organizar suas configurações e imagens sem poluir visualmente seu pendrive ou sua pasta `Documentos`:

- **`.markmed-user-data`** — guarda suas preferências, histórico de arquivos abertos e sessão portátil;
- **`.markmed-imagens`** — guarda imagens e capturas coladas nos prontuários.

---

## Como o MarkMed cria automaticamente

1. Na primeira abertura (ou clicando em **Arquivo → Configurar Pastas Iniciais...**), escolha onde deseja salvar as pastas:
   - **No pendrive (versão portátil / AppImage):** o programa já sugere a própria pasta onde o executável está;
   - **No computador instalado:** o programa sugere `Documentos/MarkMed` *(você pode clicar em **Escolher pasta...** e escolher outra pasta se preferir)*.
2. Clique em **Autorizar e criar pastas**.
3. O MarkMed cria ambas as pastas já configuradas como **ocultas** no Windows (`attrib +h`) e no Linux/macOS (nome iniciado com `.`).

---

## Como criar manualmente (se preferir fazer sozinho)

Caso prefira criar as pastas por conta própria no pendrive ou no computador:

### No Windows
1. Abra a pasta onde está o `markmed-win-x64-...-portable.exe` (ou `Documentos\MarkMed`).
2. Crie duas pastas novas:
   - `.markmed-user-data`
   - `.markmed-imagens`
3. Para deixá-las ocultas no Windows Explorer: clique com o botão direito em cada pasta → **Propriedades** → marque **Oculto** → **OK** *(ou no Prompt de Comando: `attrib +h .markmed-user-data` e `attrib +h .markmed-imagens`)*.
4. Caso use a pasta `.markmed-imagens` em outro caminho, abra **Preferências → Imagens** no MarkMed e selecione a pasta criada.

### No Linux / macOS
1. Na pasta do `.AppImage` (ou em `~/Documentos/MarkMed`), basta criar as pastas começando com ponto (`.`):
   ```sh
   mkdir -p .markmed-user-data .markmed-imagens
   ```
2. Pastas iniciadas com ponto já ficam automaticamente ocultas nos gerenciadores de arquivos (use `Ctrl + H` no gerenciador para visualizar quando quiser).

---

> **Compatibilidade:** se você já usava a pasta sem ponto `markmed-user-data` da versão anterior, o MarkMed continua reconhecendo ela normalmente.
