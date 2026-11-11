# Segurança Jurídica e LGPD para Médicos

Um dos maiores problemas enfrentados por médicos em hospitais e clínicas é ficar refém de **prontuários eletrônicos instáveis** ou perder o acesso ao histórico de atendimentos quando mudam de vínculo, quando o sistema sofre pane ou quando há questionamento meses depois.

---

## Como um backup próprio aumenta sua segurança jurídica

1. **Preservação do raciocínio clínico e condutas:** em casos de **auditorias, glosas de convênios, sindicâncias administrativas ou no CRM e ações judiciais**, ter acesso às suas próprias evoluções detalhadas ajuda a comprovar condutas tomadas, horários, pedidos de exames e orientações registradas.
2. **Independência contra falhas de TI do hospital:** se o servidor hospitalar sair do ar, corromper uma evolução ou perder dados em uma migração de sistema, suas anotações originais permanecem intactas no seu pendrive e no seu backup na nuvem.
3. **Rastreabilidade temporal:** organizar os arquivos com data e hora no nome e mantê-los no Google Drive cria uma linha do tempo consistente dos registros e de suas modificações.
4. **Formato aberto e eterno (`.md`):** arquivos Markdown são **texto puro**. Diferente de bancos de dados proprietários de empresas que podem falir ou mudar de software, um arquivo `.md` abre em qualquer computador, celular ou editor de texto mesmo após 20 ou 30 anos.

---

## Cuidados essenciais com Sigilo Médico e LGPD

O MarkMed salva seus documentos ativos em texto simples (`.md`) no local que você escolher (pendrive ou computador) para garantir máxima rapidez e portabilidade, e oferece um **Backup Criptografado com senha (`.mmbak` em AES-256-GCM)** integrado para proteger cópias enviadas à nuvem.

Ao lidar com informações de saúde (dados sensíveis pela **LGPD** e protegidos pelo **sigilo médico**), siga estas boas práticas:

- **Proteção física do pendrive:** nunca deixe o pendrive esquecido em computadores compartilhados de posto de enfermagem ou consultório. Sempre feche o programa e ejete o pendrive ao sair.
- **Minimize identificação quando possível:** caso use os arquivos apenas como rascunho de apoio durante o plantão, avalie usar apenas **iniciais + número do leito/atendimento** no texto local, inserindo a identificação completa diretamente no sistema oficial do hospital.
- **Conta Google protegida:** use uma conta com **senha forte e verificação em duas etapas (2FA)** obrigatória no Google Drive.
- **Use o Backup Criptografado (`.mmbak`) para a nuvem:** gere seu pacote `.mmbak` com senha forte diretamente no MarkMed (ícone de cadeado na barra lateral ou **Arquivo → Backup Criptografado de Pacientes...**) antes de subir cópias para o Google Drive/OneDrive, mantendo a senha guardada com segurança para restaurar dentro do programa quando precisar.
- **Lembrete legal:** os registros mantidos no MarkMed e no seu backup funcionam como **cópia de segurança e apoio profissional do médico**, não substituindo a obrigação de preencher o prontuário oficial da instituição de saúde onde o atendimento ocorre.
