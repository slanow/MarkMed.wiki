# Bem-vindo à Wiki do MarkMed

O **MarkMed** é um editor de textos e prontuários **gratuito, offline e portátil**, criado para ajudar **médicos** a trabalharem com velocidade, segurança e tranquilidade durante plantões, atendimentos ambulatoriais e visitas hospitalares.

---

## Por que o MarkMed existe?

Quem atende na linha de frente conhece a rotina dos **prontuários eletrônicos ruins**:
- Sistemas hospitalares pesados e lentos;
- Travamentos no meio da evolução do paciente;
- Quedas de conexão que apagam tudo o que você acabou de digitar;
- Caixas de texto que quebram quando você tenta colar um texto formatado.

O **MarkMed** resolve isso tirando o risco da sua digitação:

1. **Você escreve offline**, sem depender da internet ou do servidor lento do hospital.
2. **Seu texto é salvo automaticamente** (por tempo — de `1s` a `60s` — ou a cada tecla **`Enter`**), com nome do arquivo definido automaticamente pela primeira linha (`<Nome-Paciente>_YYYY-MM-DD_HH-mm.md`).
3. **Você cola no prontuário do hospital com 1 clique** usando o botão **`Copiar TXT`**, que remove formatações invisíveis e Markdown para evitar erros ao colar.
4. **Tudo pode ficar em um pendrive** com pastas ocultas (`.markmed-user-data` e `.markmed-imagens`), barra de espaço disponível no rodapé e **backup criptografado com senha (`.mmbak`)** pronto para subir ao Google Drive.

---

## Principais Funções do Aplicativo

### ⚡ Agilidade no Plantão e na Evolução
- **Botão `Copiar TXT` (texto limpo e sem espaçamento duplo):** na barra superior, menu *Editar* ou clique direito, converte a evolução inteira (ou apenas o trecho selecionado) em texto simples com quebra de linha simples entre parágrafos — sem símbolos de Markdown nem linhas em branco extras ao colar no sistema do hospital.
- **Auto-salvar flexível (por tempo ou ao apertar `Enter`):** salve automaticamente a cada `1s`, `3s`, `5s`, `10s`, `30s` ou `60s`, ou ative o salvamento instantâneo **sempre que apertar `Enter`**.
- **Nome do arquivo automático pelo paciente:** ao digitar o nome/iniciais do paciente na primeira linha do prontuário, o arquivo é sugerido e salvo automaticamente no padrão `<Nome-Paciente>_AAAA-MM-DD_HH-mm.md` (mantendo data e hora no nome do arquivo sem poluir o texto), e a barra superior exibe apenas o nome do arquivo sem poluir a tela com o caminho das pastas.
- **Corretor ortográfico ativo por padrão no idioma do sistema:** já vem ligado automaticamente em português (`pt-BR`) ou no idioma do seu computador.
- **Atalho `Ctrl + P` (`Cmd + P`) para Imprimir:** imprima rapidamente qualquer evolução ou receita com `Ctrl + P` (e use `Ctrl + Alt + P` para abertura rápida de arquivos).
- **Formatação limpa em tempo real:** crie títulos, listas, checklists de pendências, tabelas, negrito/itálico, imagens e fórmulas enquanto vê o texto pronto na tela (ou alterne para modo Código-Fonte quando quiser) — consulte nosso [Tutorial Completo de Markdown para Leigos](Tutorial-de-Markdown).
- **Modos de concentração e leitura:** use os modos **Foco** (destaca o parágrafo atual), **Máquina de Escrever** (mantém a linha centralizada) e **Somente Leitura** para revisar condutas sem alterar nada por engano.

### 💾 Modo Pendrive e Organização
- **100% offline e portátil:** rode direto de um pendrive em **Windows** (`-portable.exe`), **Linux** (`.AppImage`) ou **macOS** sem precisar instalar nada nem deixar rastro no computador do hospital *(compatível inclusive com pendrives **exFAT** e **FAT32**)*.
- **Configuração automática de pastas ocultas (sem fechar o app):** na primeira abertura, o MarkMed solicita autorização para criar `.markmed-user-data` (preferências e histórico) e `.markmed-imagens` (imagens coladas nos prontuários) e já passa a usá-las imediatamente na mesma sessão.
- **Lembrete para ejetar o pendrive ao fechar:** ao encerrar o MarkMed utilizando um pendrive, o programa exibe um lembrete amigável para que você ejete o dispositivo com segurança pelo sistema operacional (com link direto para o tutorial e opção de não mostrar novamente).
- **Barra lateral com botões rápidos (`Abrir Pasta`, `Nova Pasta`, `Novo Prontuário`):** crie novas pastas e prontuários com 1 clique diretamente na tela inicial da barra lateral, com indentação hierárquica clara e guias visuais de árvore.
- **Aviso e barra de espaço livre do pendrive:** verifica o armazenamento logo ao abrir para alertar se houver pouco espaço disponível e exibe uma barra discreta no rodapé com porcentagem e valores livres/totais (com opção de ocultar).

### 🔐 Segurança, Backup e Visual
- **Backup criptografado com senha (`.mmbak`) integrado:** gere pacotes protegidos por senha com criptografia **AES-256-GCM** das suas evoluções e imagens para enviar ao Google Drive em conformidade com a LGPD, e descriptografe/restaure dentro do próprio programa (ícone de cadeado na barra lateral ou menu *Arquivo*).
- **Formato aberto e duradouro (`.md`):** seus arquivos ativos ficam salvos em texto puro Markdown, legíveis em qualquer computador ou celular mesmo daqui a décadas, com exportação rápida para **PDF** e **HTML**.
- **Temas Claro e Escuro:** interface pensada para uso confortável tanto em consultórios iluminados quanto em plantões noturnos (com opção de seguir automaticamente o tema do sistema).

---

## Como Criar Pastas e Novos Prontuários (Passo a Passo)

### 1. Abra a sua pasta principal de atendimentos (ex.: `Prontuarios` no pendrive)
1. Na barra lateral esquerda, você verá os botões **Abrir Pasta**, **Nova Pasta** e **Criar Arquivo** *(ou o ícone **`+`** no canto inferior da barra lateral, ou pelo menu **Arquivo → Abrir Pasta...**)*.
2. Clique em **Criar Arquivo** para começar um novo prontuário em branco na hora *(igual ao atalho **`Ctrl + T`**)*, ou clique em **Abrir Pasta** / **Nova Pasta** para abrir a pasta do pendrive onde você guarda suas evoluções (por exemplo, `Prontuarios`).
3. A partir daí, todas as suas pastas e arquivos aparecem organizados na barra lateral.

### 2. Como criar pastas para organizar por mês ou plantão
1. Na barra lateral esquerda, clique no ícone de **Nova Pasta** ao lado do nome da pasta aberta *(ou clique com o **botão direito** sobre qualquer pasta e escolha **Nova Pasta**)*.
2. Digite o nome desejado *(por exemplo, `2026-11` ou `Plantao_11_11`)* e aperte **`Enter`**.
3. Você pode repetir o processo para criar subpastas dentro de subpastas e organizar seus plantões, ambulatórios ou enfermarias.

### 3. Como criar um novo prontuário
Você pode criar um prontuário novo de **dois jeitos**:

- **Jeito mais rápido (com nome automático do paciente):**
  1. Com sua pasta de atendimento aberta na barra lateral, abra um arquivo em branco apertando **`Ctrl + T`** *(no Mac, **`Cmd + T`**)*, clicando no botão **Criar Arquivo** ou em **Arquivo → Novo Arquivo**.
  2. Na **primeira linha** do documento, digite o **nome do paciente** *(ou iniciais + leito, se preferir)*.
  3. Ao apertar **`Enter`** ou pausar a digitação por cerca de 1,5 segundo, o MarkMed já cria/renomeia o arquivo automaticamente na pasta aberta como **`Nome-do-Paciente_AAAA-MM-DD_HH-mm.md`** — com a data e a hora no nome do arquivo sem sujar o texto da evolução.
  4. *(Se você não tiver nenhuma pasta aberta na barra lateral, basta digitar normalmente e apertar **`Ctrl + S`** / **`Cmd + S`** ao salvar: o nome sugerido já virá preenchido nesse padrão.)*

- **Criando direto pelo botão da barra lateral ou em uma subpasta:**
  1. Clique no ícone de **Criar Arquivo** ao lado do nome da pasta aberta *(ou clique com o **botão direito** sobre a subpasta desejada, ex.: `Plantao_11_11`, e escolha **Novo Arquivo**)*.
  2. Digite um nome temporário ou inicial *(ex.: `paciente1`)* e aperte **`Enter`**.
  3. Ao abrir o arquivo e digitar o nome completo do paciente na **primeira linha**, o MarkMed também atualiza automaticamente o nome do arquivo para **`Nome-do-Paciente_AAAA-MM-DD_HH-mm.md`**.

---

## Por onde começar?

| Guia | O que você vai encontrar |
| :--- | :--- |
| [💾 Instalação e Modo Pendrive](Instalacao-e-Modo-Pendrive) | Como baixar no Windows, Linux ou macOS e usar o MarkMed no pendrive. |
| [🔌 Como Formatar o Pendrive (exFAT)](Como-Formatar-o-Pendrive-em-exFAT) | Qual sistema de arquivos funciona em Windows, Linux e Mac e passo a passo para formatar. |
| [📂 Pastas e Configuração Inicial](Pastas-e-Configuracao-Inicial) | Como funcionam as pastas ocultas `.markmed-user-data` e `.markmed-imagens` (criação automática ou manual). |
| [⚡ Fluxo de Plantão](Fluxo-de-Plantao-Copiar-TXT-e-Auto-Salvar) | Nome automático do paciente na 1ª linha, **Auto-salvar**, barra lateral, barra de espaço e botão **Copiar TXT**. |
| [⌨️ Atalhos de Teclado](Atalhos-de-Teclado) | Lista completa de atalhos para Windows, Linux e macOS. |
| [☁️ Backup no Google Drive](Backup-no-Google-Drive) | Como criar backups criptografados com senha (`.mmbak`) no próprio MarkMed e enviar para a nuvem. |
| [⚖️ Segurança Jurídica e LGPD](Seguranca-Juridica-e-LGPD) | Por que ter seus registros salvos e criptografados protege sua atuação médica. |
| [❓ Perguntas Frequentes](Perguntas-Frequentes) | Respostas rápidas sobre formatos, temas Claro/Escuro, Mac bloqueando app e mais. |

---

> **Origem:** o MarkMed é um projeto de código aberto sob licença **MIT**, baseado no editor [MarkText](https://github.com/marktext/marktext).
