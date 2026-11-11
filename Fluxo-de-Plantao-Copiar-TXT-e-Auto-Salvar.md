# Fluxo de Plantão: Copiar TXT e Auto-salvar

Esta página mostra como configurar o MarkMed para não perder nenhuma linha durante o atendimento e como transferir suas evoluções para o prontuário eletrônico do hospital sem erros.

---

## 1. Configurando o Auto-salvar

Por padrão, antes de salvar automaticamente em disco, é importante **salvar o arquivo uma primeira vez** (`Ctrl + S` ou `Arquivo → Salvar`) dentro da sua pasta `Prontuarios/` no pendrive. A partir daí, o MarkMed passa a gravar tudo sozinho.

Na **barra superior** do programa (ao lado do botão `Copiar TXT`), clique no botão **`Auto-salvar`** para abrir o menu rápido:

- **Salvar por tempo:** ative a chave e escolha o intervalo desejado:
  - `1s`, `3s`, `5s`, `10s`, `30s` ou `60s`.
- **Salvar ao apertar Enter:** ative essa opção se quiser que cada novo parágrafo finalizado com `Enter` acione o salvamento imediatamente.

Você também pode combinar os dois modos (por exemplo, `5s + ↵`) ou alterar essas opções em **Preferências → Geral** e no menu **Arquivo**.

> **Dica de plantão:** em computadores instáveis ou com queda frequente de energia, usar **`Salvar ao apertar Enter`** junto com um intervalo curto (como `3s` ou `5s`) reduz praticamente a zero o risco de perder texto.

---

## 2. Copiando para o prontuário do hospital (`Copiar TXT`)

Muitos prontuários eletrônicos hospitalares rejeitam formatações ocultas (HTML, negritos copiados de editores comuns) ou exibem símbolos de Markdown (`#`, `**`, `-`) se você usar um `Ctrl + C` tradicional.

No MarkMed, use o recurso de texto comum:

1. **Pela barra superior (mais rápido):** clique no botão **`Copiar TXT`**. O botão mudará rapidamente para **`Copiado!`** confirmando que o texto limpo está na área de transferência.
2. **Pelo menu ou clique direito:**
   - Clique em **`Editar → Copiar como Texto Simples`**, ou
   - Clique com o botão direito dentro do editor → **`Copiar como Texto Simples`**, ou
   - Use a Paleta de Comandos (`Editar: Copiar como Texto Simples`).
3. **Vá até o prontuário eletrônico do hospital e cole (`Ctrl + V`).**

### Texto selecionado vs. documento inteiro
- **Se você selecionar apenas um trecho** antes de clicar em `Copiar TXT` (ou `Copiar como Texto Simples`), apenas aquele trecho será convertido em texto comum.
- **Se você não selecionar nada**, o MarkMed copia **o documento inteiro** em texto comum limpo.

---

## 3. Nome automático do arquivo e Barra Lateral

- **Nome automático pela 1ª linha:** ao começar um prontuário digitando o nome do paciente na primeira linha, o MarkMed passa a sugerir e atualizar automaticamente o nome do arquivo no formato **`<Nome-Paciente>_YYYY-MM-DD_HH-mm.md`** (adicionando a data e hora de criação apenas no nome do arquivo salvo, sem poluir o texto da evolução).
- **Barra lateral ativada + botão rápido:** a barra lateral com seus arquivos abertos e pastas já inicia visível e pode ser mostrada ou ocultada rapidamente pelo botão no canto superior esquerdo.
- **Espaço livre no pendrive/disco:** na parte inferior da janela, uma barra discreta mostra a porcentagem de uso e o espaço disponível (além de avisar logo ao abrir caso o pendrive esteja quase cheio). Você pode ocultá-la a qualquer momento e reexibi-la em **Preferências → Geral**.

---

## 4. Temas Claro e Escuro

O MarkMed mantém apenas dois modos visuais objetivos — **Claro** e **Escuro** — pensados para reduzir o cansaço visual:
- **Claro:** ideal para consultórios e ambientes bem iluminados durante o dia.
- **Escuro:** ideal para plantões noturnos e salas com pouca luz.

Você pode alternar entre eles pelo menu **Tema** ou em **Preferências → Tema** (também é possível seguir automaticamente a aparência do sistema).
