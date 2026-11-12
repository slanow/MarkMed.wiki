# Avisos de Segurança no Windows: Como Desbloquear e Abrir

Ao baixar o executável do **MarkMed** (`.exe` portátil ou instalador `.exe`) em um computador com **Windows 10 ou Windows 11**, o sistema pode exibir duas telas de proteção:

1. **Aviso Amarelo de Segurança:** *"Talvez esses arquivos sejam prejudiciais ao computador"* (ao copiar ou mover para a Área de Trabalho / Pendrive).
2. **Tela Azul do SmartScreen:** *"O Windows protegeu o computador — Fornecedor desconhecido"* (ao tentar executar pela primeira vez).

> 🛡️ **Fique tranquilo:** O MarkMed é um software **100% gratuito, seguro e de código aberto**. O código pode ser auditado publicamente no GitHub. Esses avisos acontecem apenas porque o executável foi baixado da internet e ainda não possui um certificado comercial pago corporativo da Microsoft.

---

## 1. Como resolver o Aviso Amarelo (*"Talvez esses arquivos sejam prejudiciais"*)

Esse aviso é gerado pelo mecanismo **Mark of the Web** do Windows, que bloqueia preventivamente arquivos executáveis baixados por navegadores (Chrome, Edge, Firefox).

### Passo a passo para desbloquear em 3 cliques:
1. Abra a pasta onde você baixou o arquivo (geralmente a pasta **Downloads**).
2. Clique com o **botão direito** no arquivo do MarkMed (ex.: `markmed-win-x64-0.26.4-portable.exe`) e selecione **Propriedades**.
3. Na aba **Geral**, vá até a parte inferior (seção **Segurança**).
4. Marque a caixinha **Desbloquear** (*Unblock*).
5. Clique em **Aplicar** e depois em **OK**.

Pronto! Agora você pode mover o arquivo para a sua Área de Trabalho ou para o seu pendrive sem que o Windows volte a exibir esse aviso.

---

## 2. Como resolver a Tela Azul (*"O Windows protegeu o computador / SmartScreen"*)

Na primeira vez que você clica para abrir o MarkMed em um computador Windows, o **Microsoft Defender SmartScreen** impede a abertura automática porque ainda não reconhece o executável de um projeto comunitário independente.

### Passo a passo para abrir:
1. Na janela azul do SmartScreen, clique no link **Mais informações** (*More info*), localizado logo abaixo do texto explicativo.
2. Dois botões aparecerão na parte inferior: clique em **Executar assim mesmo** (*Run anyway*).

Após esse primeiro clique, o Windows memoriza a sua escolha naquele computador e **não volta a exibir essa janela azul** nas próximas vezes.

---

## Dica de Ouro para o Plantão (Uso no Pendrive)

Para evitar ter que fazer isso em computadores diferentes do hospital:
1. Faça o desbloqueio (**Propriedades → Desbloquear**) no seu computador pessoal antes de copiar o executável para o pendrive.
2. Ao conectar o pendrive no computador do hospital pela primeira vez, se aparecer a tela azul do SmartScreen, clique em **Mais informações → Executar assim mesmo**.
