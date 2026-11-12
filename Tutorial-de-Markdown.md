# Tutorial Completo de Markdown (Para Leigos e Médicos)

O **Markdown** é a forma mais simples, rápida e duradoura de escrever textos no computador. Em vez de você ficar tirando a mão do teclado para clicar em botões como "Negrito", "Títulos" ou "Listas", você usa pequenos símbolos comuns do teclado (como `#`, `*` ou `-`).

O **MarkMed** é um editor visual (**WYSIWYG**): no momento em que você digita o símbolo e o texto, ele **formata na hora diante dos seus olhos**, deixando o documento bonito e pronto para leitura, impressão ou cópia limpa para o prontuário eletrônico.

---

## 📌 Sumário
1. [O que é Markdown e por que é perfeito para médicos?](#1-o-que-é-markdown-e-por-que-é-perfeito-para-médicos)
2. [Títulos e Cabeçalhos (`#`)](#2-títulos-e-cabeçalhos)
3. [Destaques no Texto: Negrito, Itálico e Riscado](#3-destaques-no-texto-negrito-itálico-e-riscado)
4. [Listas com Marcadores e Listas Numeradas](#4-listas-com-marcadores-e-listas-numeradas)
5. [Listas de Tarefas e Pendências (Checklists `[ ]`)](#5-listas-de-tarefas-e-pendências-checklists)
6. [Linha Divisória Horizontal (`---`)](#6-linha-divisória-horizontal)
7. [Citações e Avisos Clínicos em Destaque (`>`)](#7-citações-e-avisos-clínicos-em-destaque)
8. [Tabelas Simples](#8-tabelas-simples)
9. [Imagens e Fotos de Exames](#9-imagens-e-fotos-de-exames)
10. [Links e Referências](#10-links-e-referências)
11. [Como funciona o recurso "Copiar TXT" do MarkMed](#11-como-funciona-o-recurso-copiar-txt-do-markmed)
12. [Tabela Resumo (Guia Rápido de Bolso)](#12-tabela-resumo-guia-rápido-de-bolso)

---

## 1. O que é Markdown e por que é perfeito para médicos?

- **Não trava nem corrompe:** seus arquivos são gravados em texto puro (`.md`). Mesmo daqui a 30 anos, qualquer computador, celular ou bloco de notas continuará abrindo seus arquivos.
- **Velocidade pura no plantão:** você nunca perde tempo procurando botões de formatação no mouse.
- **Compatibilidade total com prontuários eletrônicos:** ao terminar a evolução, o botão **Copiar TXT** do MarkMed remove as marcações e entrega o texto perfeitamente espaçado para colar no sistema do hospital (MV, Tasy, etc.).

---

## 2. Títulos e Cabeçalhos

Para criar títulos ou separar seções da evolução (Identificação, Queixa Principal, HDA, Exame Físico, Conduta), use o símbolo de **jogo da velha (`#`)** seguido de um espaço:

```markdown
# Título Principal (Nome do Paciente ou Diagnóstico)
## Subtítulo (Ex: Exame Físico, Conduta)
### Tópico Menor (Ex: Ausculta Cardíaca)
```

> 💡 **Dica MarkMed:** A primeira linha `# Nome do Paciente` é usada pelo MarkMed para sugerir e salvar o arquivo automaticamente com o nome do paciente, data e hora!

---

## 3. Destaques no Texto: Negrito, Itálico e Riscado

Para destacar medicamentos, dosagens, alertas de alergia ou resultados importantes:

| O que você quer | O que você digita | Como aparece na tela |
| :--- | :--- | :--- |
| **Negrito** | `**Alergia grave à Penicilina**` | **Alergia grave à Penicilina** |
| *Itálico* | `*in vitro*` ou `_in vitro_` | *in vitro* |
| **_Negrito e Itálico_** | `***urgente***` | ***urgente*** |
| ~~Riscado~~ | `~~Conduta suspensa~~` | ~~Conduta suspensa~~ |

*(Você também pode usar os atalhos clássicos do teclado: selecione a palavra e aperte `Ctrl + B` para negrito ou `Ctrl + I` para itálico).*

---

## 4. Listas com Marcadores e Listas Numeradas

### Lista Simples (Marcadores de bolinha)
Digite um **hífen (`-`)** ou **asterisco (`*`)** seguido de um espaço:

```markdown
- Dipirona 1g EV agora se dor
- Ceftriaxona 1g EV 12/12h
- Hidratação venosa SF 0.9% 1000ml
```

### Lista Numerada
Basta digitar o número seguido de um ponto e espaço (`1. `):

```markdown
1. Avaliar TC de Crânio
2. Checar resultado de troponina
3. Discutir caso com a UTI
```
*(Ao apertar `Enter`, o MarkMed numera a próxima linha automaticamente).*

---

## 5. Listas de Tarefas e Pendências (Checklists)

Perfeito para acompanhar pendências do plantão, exames aguardando resultado ou checagem de leitos:

```markdown
- [ ] Aguarda resultado de Hemograma
- [ ] Solicitar vaga na Enfermaria
- [x] Prescrição do dia checada e assinada
```

> 💡 **No MarkMed:** Você pode **clicar com o mouse diretamente na caixinha** na tela para marcar como feito (`[x]`) ou desmarcar (`[ ]`)!

---

## 6. Linha Divisória Horizontal

Para separar visualmente a evolução da manhã da evolução da tarde, ou o histórico clínico das prescrições, digite **três hífens** em uma linha vazia e aperte `Enter`:

```markdown
---
```

Isso cria uma linha fina e elegante que organiza o prontuário.

---

## 7. Citações e Avisos Clínicos em Destaque

Para dar ênfase a uma informação relatada pelo paciente, orientação de acompanhante ou alerta da equipe multiprofissional, use o sinal de **maior (`>`)**:

```markdown
> Paciente nega comorbidades prévias e relata início súbito da dor há 2 horas.
```

No MarkMed, isso gera um bloco recuado com barra lateral de destaque.

---

## 8. Tabelas Simples

Tabelas em Markdown são muito fáceis. Use a barra vertical (`|`) para separar as colunas:

```markdown
| Horário | PA (mmHg) | FC (bpm) | SpO2 (%) |
| :--- | :--- | :--- | :--- |
| 08:00 | 120/80 | 72 | 98 |
| 12:00 | 140/90 | 84 | 97 |
| 16:00 | 130/80 | 76 | 99 |
```

> 💡 **No MarkMed:** Você nem precisa digitar as barras se não quiser! Basta digitar `/tabela` ou usar o menu superior para inserir uma tabela interativa com linhas e colunas ajustáveis pelo mouse.

---

## 9. Imagens e Fotos de Exames

Se você tirou foto de um ECG, lesão de pele ou laudo de exame:
1. Basta dar **`Ctrl + C`** na imagem e **`Ctrl + V`** dentro do MarkMed!
2. O MarkMed salva a imagem automaticamente na pasta protegida `.markmed-imagens` do pendrive e insere o código:
   ```markdown
   ![ECG Admissão](caminho_da_imagem.png)
   ```
3. A imagem aparece instantaneamente no meio da sua anotação clínica.

---

## 10. Links e Referências

Para adicionar links rápidos para calculadoras médicas (MDCalc), protocolos ou artigos:

```markdown
[Calculadora CHA2DS2-VASc](https://www.mdcalc.com/calc/38/cha2ds2-vasc-score-atrial-fibrillation-stroke-risk)
```

O texto entre colchetes `[ ]` é o que aparece na tela; o endereço entre parênteses `( )` é o link clicável.

---

## 11. Como funciona o recurso "Copiar TXT" do MarkMed

Um dos maiores diferenciais do MarkMed para médicos é o botão **`Copiar TXT`** na barra superior (ou clique com botão direito → *Copiar TXT*):

1. Você escreve com títulos bonitos, negritos, listas e checklists.
2. Na hora de passar para o sistema do hospital, clique em **Copiar TXT**.
3. O MarkMed:
   - Converte listas e títulos em parágrafos limpos;
   - Remove os caracteres especiais de Markdown para não poluir o sistema;
   - **Garante que não haja linhas em branco duplas**, fazendo o texto encaixar perfeitamente na caixa de evolução do prontuário hospitalar.

---

## 12. Tabela Resumo (Guia Rápido de Bolso)

| Recurso | Como digitar | Exemplo rápido |
| :--- | :--- | :--- |
| **Título 1** | `# Texto` | `# João da Silva - 45 anos` |
| **Subtítulo 2** | `## Texto` | `## Conduta e Prescrição` |
| **Negrito** | `**Texto**` | `**Dose máxima**` |
| **Itálico** | `*Texto*` | `*in loco*` |
| **Lista com bolinha** | `- Item` | `- Dipirona 1g EV` |
| **Lista numerada** | `1. Item` | `1. Solicitar Raio-X` |
| **Checklist** | `- [ ] Tarefa` | `- [ ] Checar potássio` |
| **Linha separadora** | `---` | `---` |
| **Alerta / Citação** | `> Texto` | `> Alerta: Alérgico a iodo` |
| **Copiar para o Hospital** | *(Botão do App)* | Clique em **Copiar TXT** no topo |
