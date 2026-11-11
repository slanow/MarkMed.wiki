# Minitutorial: Backup no Google Drive

Ao terminar o plantão ou o dia de consultório, fazer uma cópia dos seus arquivos do pendrive para o **Google Drive** garante que seus registros não dependam de um único dispositivo físico (que pode quebrar ou ser perdido).

---

## Passo 1 — Mantenha os prontuários organizados no pendrive

Crie uma estrutura simples por **ano-mês** e por **data/plantão**. Isso facilita encontrar qualquer atendimento meses ou anos depois:

```text
📁 Meu_Pendrive/
├── 📁 MarkMed/
│   ├── markmed-win-x64-0.26.0-portable.exe
│   ├── 📁 .markmed-user-data/
│   └── 📁 .markmed-imagens/
└── 📁 Prontuarios/
    └── 📁 2026-11/
        ├── 📁 Plantao_10_11/
        │   ├── 01-evolucao-paciente-leito-04.md
        │   └── 02-admissao-paciente-leito-09.md
        └── 📁 Ambulatorio_11_11/
            └── consulta-retorno-joao-s.md
```

---

## Passo 2 — (Recomendado pela LGPD) Gere um backup criptografado `.mmbak` dentro do MarkMed

Se os arquivos contiverem **dados que identificam o paciente** (nome completo, CPF, prontuário), use o **Backup Criptografado** integrado do próprio MarkMed (disponível desde a versão `0.26.0`):

1. Clique no ícone de **cadeado (Backup)** no rodapé da barra lateral esquerda *(ou em **Arquivo → Backup Criptografado de Pacientes...**)*.
2. Selecione a pasta dos seus prontuários *(opcionalmente inclua a pasta de imagens e de configurações)*.
3. Digite e confirme uma **senha forte** e salve o arquivo gerado com extensão **`.mmbak`** *(protegido com criptografia **AES-256-GCM**)*.
4. Para restaurar depois (em outro computador ou quando precisar consultar), abra a mesma janela no MarkMed, vá na aba **Descriptografar / Restaurar**, escolha o arquivo `.mmbak` e informe a sua senha.

Assim, mesmo que alguém acesse a nuvem indevidamente, seus prontuários permanecem protegidos por criptografia forte. *(Alternativamente, você também pode usar um `.zip` com senha pelo 7-Zip/WinRAR.)*

---

## Passo 3 — Abra o Google Drive

1. No navegador (Chrome, Edge, Firefox ou Safari), acesse **[https://drive.google.com](https://drive.google.com)**.
2. Faça login na sua conta Google *(de preferência com **verificação em duas etapas** ativada)*.
3. Crie uma pasta chamada **`Backup_MarkMed`** no seu Google Drive e entre nela.

---

## Passo 4 — Copie do pendrive para o Google Drive

Escolha o jeito que achar mais prático:

### Jeito 1 — Copiar e Colar (`Ctrl + C` e `Ctrl + V`)
1. Abra o explorador de arquivos do seu computador e entre no pendrive (`Prontuarios/`).
2. Clique na pasta do plantão (ou no `.zip` com senha) e aperte **`Ctrl + C`** *(no Mac, **`Cmd + C`**)*.
3. Volte para a aba do navegador com a pasta **`Backup_MarkMed`** aberta no Google Drive.
4. Clique na área vazia da lista de arquivos e aperte **`Ctrl + V`** *(no Mac, **`Cmd + V`**)*.
5. Em navegadores modernos (Chrome, Edge, Brave), o envio começa automaticamente.

### Jeito 2 — Arrastar e Soltar
1. Deixe a pasta do pendrive aberta em uma janela menor ao lado da janela do navegador com o Google Drive.
2. Clique na pasta ou arquivo no pendrive, **arraste para dentro do Google Drive** e solte.

### Jeito 3 — Botão `+ Novo`
1. No canto superior esquerdo do Google Drive, clique em **`+ Novo`**.
2. Escolha **`Upload de pasta`** (para enviar uma pasta inteira do plantão) ou **`Upload de arquivo`** (para enviar um `.zip` ou arquivos `.md` avulsos).
3. Selecione os arquivos dentro do seu pendrive e confirme.

---

## Passo 5 — Confirme antes de retirar o pendrive

1. Observe o aviso no canto inferior direito do Google Drive até aparecer o **ícone verde de conclusão ("Uploads concluídos")**.
2. Feche o MarkMed.
3. Use a opção **"Remover hardware com segurança / Ejetar"** do sistema operacional antes de puxar o pendrive da porta USB, evitando corromper arquivos.
