# Tekila Launcher

Launcher portável para Windows focado em gerenciar múltiplos ports de GTA VI no PC (**VODKA**, **LARP AMD**, **LARP NVIDIA**, **LARP Iceboerg**, **Foxhound**, **ReVIctory**, **MiniXS**, **Sixmoon**, **4 Players Co-op** e mais), mods, saves multi-port com `%` de progresso, co-op LAN/VPN, gráficos, controles e diagnósticos — com visual **Vice Neon**.

> **Aviso:** este repositório contém **apenas o executável oficial para download e uso**. Não inclui nem distribui arquivos do jogo.

## Como baixar e usar

1. Acesse **[Releases](https://github.com/ianjos1993/TekilaLauncherGTAVI/releases/latest)** e baixe o **`Tekila-Launcher.exe`**.
2. Coloque o executável onde preferir e execute (portável, não precisa instalar).
3. Na aba **Início**, clique em **Detectar automaticamente** ou **Selecionar pasta...** para indicar onde está o `game_scarlett_master.exe`.
4. Na aba **Biblioteca**:
   - **Já tem um port instalado no PC?** Clique em **`+ Adicionar pasta já instalada`** (ou **`+ Adicionar port existente`** na barra lateral) para o Tekila Launcher reconhecer o executável (`bin\larp.exe`, `vodka.exe`, `victory.exe`, `revictory.exe`, `jaxe.exe`, `sixmoon.exe`, etc.) e liberar o botão **▶ JOGAR** na hora, sem reinstalar.
   - **Quer instalar um port novo?** Escolha na grade (**VODKA**, **LARP AMD**, **LARP NVIDIA**, etc.) e instale com 1 clique em **Origem & Builds** com detecção automática de GPU e suporte a pacotes leves `UPDATE.zip`.

## Recursos principais

- **Biblioteca de Ports + PortWatch VI:** grade visual Vice Neon, busca, filtros por GPU, barra lateral **Seus Ports** e importação de pastas já instaladas.
- **Mods & Extensões (1 clique):**
  - **[Tekila Trainer](https://github.com/ianjos1993/TekilaTrainerGTAVI)** *(menu Vice Neon com mouse + modo compacto, velocímetro + barra de combustível ao vivo, 56 armas reais com silenciadores, 327 veículos e ícones PNG — baseado em `worldsmith` por `worldsmithh`, GPL-3.0)*
  - **truekeys**, **Kerosene**, **Protagonist Swap**, **VISE (Script Extender + Luau)**, **Menyoo DX12**, **VImenu**, **MFG Unlocker**, **LarpFPV**, **FlyingCars VI**, **Quicksilver VI**, **Open All Interiors**
  - **Importar mod local** (`.dll`, `.asi`, `.luau` ou `.zip`) com backup automático do save antes de instalar + **Ordem de Carga**.
- **Saves & Backups Multi-Port:** exibe **missão atual e `%` exata** no save ativo, backups `.zip`, **Saves de Outros Ports** (*Trazer para cá*) e **Jogadores**, com backup automático ao clicar em **JOGAR** e integração com **Google Drive**.
- **Hub Co-op (até 4 jogadores):** sala P2P direta sobre UDP (LAN, Radmin VPN, ZeroTier ou Tailscale) com código compartilhável, ping e chat.
- **Gráficos & Controles com Filtros:** presets globais (*Baixo / Médio / Alto / Ultra*), captura interativa de teclas/mouse (`MOUSE1`–`MOUSE5`) e filtros rápidos sem acento.
- **Auto-Atualização:** verifica novas versões diretamente neste repositório com validação SHA-256.
