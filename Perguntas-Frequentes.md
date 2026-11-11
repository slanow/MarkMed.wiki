# Perguntas Frequentes (FAQ)

### 1. O botão `Copiar TXT` altera o meu arquivo original?
**Não.** O botão **`Copiar TXT`** apenas lê o conteúdo e coloca uma versão limpa (sem formatação Markdown) na área de transferência para você colar no prontuário do hospital. O seu arquivo `.md` salvo no pendrive ou no computador continua exatamente com a formatação original.

### 2. O botão `Copiar TXT` copia só um pedaço ou o texto inteiro?
Depende:
- Se você **selecionar um trecho** com o mouse e clicar em **`Copiar TXT`**, apenas o trecho selecionado vai para a área de transferência.
- Se **nada estiver selecionado**, o MarkMed copia **o texto inteiro do documento atual**.

### 3. Ativei o `Auto-salvar`, mas um documento novo ainda não salvou sozinho. Por quê?
Um documento recém-criado ("Sem título") ainda não tem nome nem pasta escolhidos no computador ou pendrive. Aperte **`Ctrl + S`** (ou `Arquivo → Salvar`) **uma primeira vez** para escolher onde gravar o arquivo; depois disso, o **Auto-salvar** por tempo e ao apertar **`Enter`** passa a salvar automaticamente todas as alterações.

### 4. Por que meus arquivos são salvos como `.md` (Markdown)?
Arquivos `.md` são documentos em **texto puro**, extremamente leves e abertos. Isso significa:
- Ocupam quase nada de espaço no pendrive;
- Não corrompem facilmente como arquivos binários complexos;
- Podem ser abertos no MarkMed, no Bloco de Notas, no celular ou em qualquer computador do futuro, garantindo longevidade aos seus registros.

### 5. Por que existem apenas os temas Claro e Escuro?
Os demais temas foram removidos propositalmente a partir da versão `0.25.0` para deixar o MarkMed mais simples, direto ao ponto e confortável tanto para consultórios iluminados (Tema Claro) quanto para plantões noturnos (Tema Escuro).

### 6. No macOS apareceu a mensagem dizendo que o app está danificado ou não pode ser aberto. O que fazer?
Isso acontece porque builds comunitários ainda não possuem assinatura paga da Apple. Após copiar o **MarkMed** para a pasta **Aplicativos**, abra o **Terminal** e execute:
```sh
xattr -d com.apple.quarantine /Applications/MarkMed.app
```

### 7. Como mantenho minhas configurações dentro do próprio pendrive?
Na primeira abertura, basta autorizar o MarkMed a criar automaticamente as pastas ocultas **`.markmed-user-data`** e **`.markmed-imagens`** ao lado do arquivo portátil (`markmed-win-x64-...-portable.exe` no Windows ou `.AppImage` no Linux). As pastas são ativadas na hora, sem precisar fechar ou reiniciar o aplicativo. Veja os detalhes em [Instalação e Modo Pendrive](Instalacao-e-Modo-Pendrive).

### 8. No Windows apareceu "O Windows protegeu o computador (Fornecedor desconhecido)". É seguro abrir?
**Sim.** Esse aviso do *Microsoft Defender SmartScreen* aparece em todo programa gratuito e de código aberto que não possui certificado comercial pago da Microsoft. Basta clicar em **Mais informações** e, em seguida, no botão **Executar assim mesmo**.

### 9. Como funciona o aviso de desmontar/ejetar o pendrive ao fechar o MarkMed?
Quando o MarkMed detecta que você está usando um pendrive, ao fechar o programa ele oferece o botão **Desmontar Pendrive e Sair**. Isso sincroniza os arquivos na memória flash (evitando corrupção) e desmonta/ejeta a unidade com segurança para você retirar o pendrive do computador do hospital. Você pode ativar ou desativar esse aviso a qualquer momento em **Preferências → Geral**.
