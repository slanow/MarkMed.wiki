# Instalação e Modo Pendrive

O **MarkMed** funciona em **Windows**, **Linux** e **macOS**, e pode ser usado tanto instalado no seu computador pessoal quanto em **modo portátil dentro de um pendrive**.

Baixe sempre a versão mais recente na página oficial:
👉 **[https://github.com/slanow/MarkMed/releases](https://github.com/slanow/MarkMed/releases)**

> **Formato do pendrive:** recomendamos usar o pendrive formatado em **`exFAT`** para funcionar sem limitações entre Windows, Linux e macOS. Veja o guia completo em [Como Formatar o Pendrive (exFAT)](Como-Formatar-o-Pendrive-em-exFAT).

---

## 1. Windows

Na seção **Assets** da última versão, você encontrará dois formatos principais:

### Opção A: Usar direto do Pendrive (Recomendado para plantões)
1. Baixe o arquivo com final **`-portable.exe`** (por exemplo, `markmed-win-x64-0.26.0-portable.exe`).
2. Conecte seu pendrive e crie uma pasta chamada **`MarkMed`**.
3. Coloque o arquivo `.exe` portátil dentro dessa pasta.
4. Na primeira abertura, autorize o MarkMed a criar automaticamente as pastas ocultas **`.markmed-user-data`** e **`.markmed-imagens`** ao lado do `.exe` (ou consulte [Pastas e Configuração Inicial](Pastas-e-Configuracao-Inicial) para criar manualmente).
5. Crie uma pasta no pendrive chamada **`Prontuarios`** para guardar os arquivos das suas evoluções.

Exemplo da organização no pendrive:

```text
📁 Meu_Pendrive/
├── 📁 MarkMed/
│   ├── markmed-win-x64-0.26.0-portable.exe
│   ├── 📁 .markmed-user-data/
│   └── 📁 .markmed-imagens/
└── 📁 Prontuarios/
```

**Por que usar a pasta `.markmed-user-data`?**
Quando o MarkMed encontra a pasta `.markmed-user-data` (ou `markmed-user-data`) ao lado do executável portátil, ele salva preferências (tema, configurações de auto-salvar, histórico) dentro do próprio pendrive — em vez de gravar dados no computador do hospital.

### Opção B: Instalar no computador pessoal
1. Baixe o arquivo com final **`-setup.exe`** (por exemplo, `markmed-win-x64-0.26.2-setup.exe`).
2. Dê dois cliques no instalador e siga os passos na tela.

### Avisos de Segurança no Windows (Aviso Amarelo e SmartScreen)
Como o MarkMed é um programa comunitário de código aberto, o Windows pode exibir dois alertas na primeira vez:
1. **Aviso Amarelo ("Talvez esses arquivos sejam prejudiciais"):** clique com o botão direito no `.exe` → **Propriedades** → na aba **Geral**, marque a opção **Desbloquear** e clique em **OK**.
2. **Tela Azul do SmartScreen ("O Windows protegeu o computador"):** clique em **Mais informações** e depois em **Executar assim mesmo**.

👉 Veja o guia visual completo e detalhado em: **[Avisos de Segurança no Windows: Como Desbloquear e Abrir](Avisos-de-Seguranca-no-Windows)**.

### Ejeção segura ao fechar
Ao fechar o MarkMed enquanto utiliza arquivos ou configurações no pendrive, o programa exibe um lembrete seguro para ejetar a unidade no sistema operacional antes de puxá-la da porta USB. Consulte o guia [Como Ejetar o Pendrive com Segurança](Ejetar-Pendrive-com-Seguranca).

---

## 2. Linux

1. Baixe o arquivo **`markmed-linux-<versao>.AppImage`** (`x64` para PCs/notebooks comuns ou `arm64` se for ARM).
2. Salve no seu computador ou na pasta `MarkMed/` do pendrive.
3. Dê permissão de execução ao arquivo:
   - **Pelo mouse:** clique com o botão direito → *Propriedades* → *Permissões* → marque *Permitir execução do arquivo como programa*.
   - **Pelo terminal:**
     ```sh
     chmod +x markmed-linux-*.AppImage
     ```
4. Para ativar o **modo portátil no pendrive**, crie também a pasta vazia **`markmed-user-data`** na mesma pasta do `.AppImage`.

---

## 3. macOS

1. Baixe o arquivo **`.dmg`** correspondente ao seu Mac:
   - **`arm64`**: Macs com chip Apple Silicon (M1, M2, M3, M4).
   - **`x64`**: Macs com processador Intel.
2. Abra o `.dmg` e arraste o ícone do **MarkMed** para a pasta **Aplicativos**.
3. Como compilações comunitárias ainda não possuem assinatura paga da Apple, na primeira abertura o macOS pode exibir aviso de aplicativo não verificado. Para liberar, abra o **Terminal** e execute:
   ```sh
   xattr -d com.apple.quarantine /Applications/MarkMed.app
   ```
4. Depois disso, o MarkMed abrirá normalmente pelo Launchpad ou pela pasta Aplicativos.
