# Como Ejetar o Pendrive com Segurança

Ao utilizar o **MarkMed** diretamente de um pendrive em consultórios, clínicas ou hospitais, **nunca puxe o pendrive direto da porta USB** sem antes ejetá-lo pelo sistema operacional.

---

## Por que isso é tão importante?

1. **Evita perda ou corrupção de prontuários:**
   O sistema operacional guarda parte das gravações recentes em memória (cache) antes de gravar fisicamente no chip do pendrive. Puxar o cabo antes da ejeção segura pode corromper o arquivo que você acabou de salvar.
2. **Evita o aviso de "Unidade com erros" no Windows:**
   Quando o pendrive é removido sem ejeção segura, o sistema deixa uma marcação interna (*dirty bit*) no sistema de arquivos (`exFAT` / `FAT32`). Na próxima vez que você conectar o pendrive em um PC com Windows, o sistema exibirá alertas de erro na unidade pedindo verificação.
3. **Garante a confidencialidade dos dados (LGPD):**
   O lembrete do MarkMed ao fechar ajuda você a não esquecer o pendrive conectado ao computador compartilhado do hospital ou ambulatório ao final do plantão.

---

## Passo a passo para ejetar com segurança

> **Importante:** Antes de ejetar no sistema, clique em **Fechar MarkMed** e aguarde 2 a 3 segundos para que o programa libere todos os arquivos abertos no pendrive.

### 🪟 No Windows (10 / 11)
1. Feche o **MarkMed** e qualquer janela do **Explorador de Arquivos** que esteja mostrando pastas do pendrive.
2. Na barra de tarefas (canto inferior direito, perto do relógio), clique na seta `^` (**Mostrar ícones ocultos**).
3. Clique no ícone de pendrive (**Remover Hardware e Ejetar Mídia com Segurança**).
4. Clique em **Ejetar** para o seu dispositivo.
5. Aguarde a notificação **"É seguro remover o hardware"** antes de puxar o pendrive.

*(Alternativa: abra **Este Computador**, clique com o botão direito sobre o ícone do pendrive e selecione **Ejetar**.)*

### 🐧 No Linux (KDE Plasma / GNOME / Ubuntu / Mint)
1. Feche o **MarkMed** e certifique-se de que nenhuma janela do gerenciador de arquivos (Dolphin / Arquivos) esteja aberta dentro do pendrive.
2. Clique no ícone de **Dispositivos / Pendrive** na bandeja do sistema (ou na barra lateral do gerenciador de arquivos).
3. Clique em **Remover com segurança** / **Ejetar** / **Desmontar**.
4. Aguarde o desaparecimento do ícone ou a confirmação de que o dispositivo pode ser desconectado.

### 🍎 No macOS
1. Feche o **MarkMed** (`Cmd + Q` ou menu).
2. No **Finder** (ou na Mesa/Desktop), clique no ícone de **Ejetar (`⏏`)** ao lado do nome do pendrive, ou clique com o botão direito e escolha **Ejetar**.
3. Aguarde o pendrive sumir da barra lateral antes de desconectá-lo.

---

## E se o sistema disser que o pendrive "está em uso"?

Se o Windows, Linux ou macOS avisar que um arquivo ainda está em uso:
1. Verifique se você realmente fechou todas as janelas do **MarkMed**.
2. Feche qualquer janela do **Explorador de Arquivos / Dolphin / Finder** que esteja navegando dentro do pendrive.
3. Aguarde cerca de 5 segundos e tente ejetar novamente.

---

## Como desativar ou reativar o lembrete no MarkMed

- Na própria janela de aviso ao fechar o MarkMed, você pode marcar a opção **"Não mostrar este aviso novamente"**.
- Para ativar ou desativar a qualquer momento, acesse **Preferências → Geral** e ajuste a opção de lembrete ao fechar usando pendrive.
