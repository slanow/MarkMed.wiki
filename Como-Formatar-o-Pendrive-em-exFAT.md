# Qual formato usar no Pendrive (e como formatar em exFAT)

Para levar o **MarkMed** e seus prontuários entre computadores diferentes (Windows nos postos/hospitais, Linux ou Mac no consultório/casa) sem incompatibilidade, o formato recomendado é **`exFAT`**.

---

## Qual formato escolher? Comparativo rápido

| Formato | Windows | Linux | macOS | Limite por arquivo | Recomendação para o MarkMed |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`exFAT`** | ✅ Sim | ✅ Sim | ✅ Sim | Sem limite prático | ⭐ **Melhor opção (padrão recomendado)** |
| **`FAT32`** | ✅ Sim | ✅ Sim | ✅ Sim | Máx. **4 GB** por arquivo | Funciona, mas pode falhar em backups `.mmbak` maiores que 4 GB e o Windows limita a 32 GB |
| **`NTFS`** | ✅ Sim | ⚠️ Depende | ❌ Só leitura (sem gravar) | Sem limite prático | Evite se alternar com Mac ou Linux |
| **`ext4` / `APFS`** | ❌ Não abre | ✅ / ❌ | ❌ / ✅ | — | Não use em pendrive de plantão |

> **Dica:** desde o **MarkMed 0.26.1**, pendrives em **`exFAT`** e **`FAT32`** funcionam normalmente tanto no Windows quanto no Linux (`.AppImage`) e macOS — inclusive com as pastas ocultas `.markmed-user-data` e `.markmed-imagens`.

---

## ⚠️ Antes de formatar

**Formatar o pendrive apaga TODOS os arquivos que estão nele.**
Antes de começar, copie tudo o que você precisa (documentos, `.exe`, `.AppImage`, pasta `Prontuarios`, backups `.mmbak`) para uma pasta temporária no seu computador.

---

## Como formatar para `exFAT` no Windows

1. Conecte o pendrive ao computador e faça cópia de segurança dos arquivos.
2. Abra o **Explorador de Arquivos** (`Win + E`) e clique em **Este Computador**.
3. Clique com o **botão direito** no ícone do pendrive → escolha **Formatar...**.
4. Em **Sistema de arquivos**, selecione **`exFAT`**.
5. Em **Rótulo do volume**, dê um nome simples (ex.: `MARKMED`).
6. Mantenha **Formatação Rápida** marcada e clique em **Iniciar** → **OK**.
7. Depois que concluir, copie de volta o MarkMed e seus prontuários para o pendrive.

---

## Como formatar para `exFAT` no Linux

### Método 1 — Pelo modo gráfico (sem terminal)

- **KDE (Kubuntu / CachyOS / Fedora KDE):** abra o **Gerenciador de Partições do KDE** (*KDE Partition Manager*), selecione o pendrive na lista à esquerda *(atenção redobrada para não selecionar o disco do sistema!)*, desmonte a partição se estiver montada, clique com o botão direito → **Formatar** → escolha **`exfat`** → **Aplicar**.
- **GNOME (Ubuntu / Mint / Fedora Workstation):** abra o aplicativo **Discos** (*GNOME Disks*), selecione o pendrive na barra lateral esquerda, clique no ícone de engrenagem ⚙️ → **Formatar partição...** → escolha **Para uso com todos os sistemas e dispositivos (`exFAT` / `FAT`)** ou personalize para **`exFAT`** → avance e confirme.

### Método 2 — Pelo terminal (rápido)

1. Descubra o identificador do pendrive com:
   ```sh
   lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINT
   ```
   *(Confirme pelo tamanho — por exemplo `/dev/sdb1` — para ter certeza absoluta de que é o pendrive.)*
2. Desmonte a partição (substitua `/dev/sdX1` pela sua):
   ```sh
   sudo umount /dev/sdX1
   ```
3. Formate em `exFAT` com um rótulo (ex.: `MARKMED`):
   ```sh
   sudo mkfs.exfat -n MARKMED /dev/sdX1
   ```
   *(Se o comando `mkfs.exfat` não estiver instalado: no Ubuntu/Debian `sudo apt install exfatprogs`; no Arch/CachyOS `sudo pacman -S exfatprogs`; no Fedora `sudo dnf install exfatprogs`.)*
4. Desconecte e conecte o pendrive novamente pelo gerenciador de arquivos e copie o MarkMed de volta.
