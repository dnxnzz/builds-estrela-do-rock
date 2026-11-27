# O que fazer upload

Crie **um repo público novo**, por exemplo `victory-otimizado-rx6600`, e envie **apenas** estes 2 arquivos desta pasta:

1. `victory-otimizado.patch` — 6,7 KB, as 3 alterações de código (LOD_CLAMP + VRAM patches)
2. `CONFIGS-OTIMIZADAS.md` — explica configs 4, 5 e 6 e como aplicar o patch

## Já está no repo `dnxnzz/testesgta`

Estes 8 arquivos já foram enviados e estão com o mesmo tamanho dos locais — **não reenvie**:

- `README.md`
- `LEIA-ME.md`
- `menu.ps1` (configs 1 a 6)
- `monitor.ps1` (painel automático)
- `Iniciar.cmd`
- `ERROS.md` (inclui ghosting)
- `PESQUISA-GHOSTING.md`
- `TESTES.md`

## NÃO enviar

| Item | Motivo |
|---|---|
| `VIctory-7900XTX-atualizada\target\`, `Okayda\target\`, `Belobug-AMD\target\` | builds + PDBs, gigabytes, específicos desta máquina |
| `D3D12\D3D12Core.dll`, `d3d12SDKLayers.dll` | DLLs da Microsoft (licença própria) — cada usuário baixa do NuGet 1.620.2 |
| `LANCADOR-VICTORY\logs\*`, `play-*.err`, `chat-*.log` | dados derivados do jogo; ~90 MB |
| `victory.toml` | contém caminhos locais (`C:\Users\dnxnz\...`) |
| `*.bak`, `*.bak2` | backups intermediate |
| `chat-*.out`, `chat-*.err` | arquivos vazios de diagnóstico |
| `GTA6.Xbox.v1.0.2.1-CYBERLEEK\` | arquivos do jogo, protegidos por copyright |

## Resumo

- **Config otimizada recomendada para compartilhar:** config 5 (no build avatarmanz com patch) e config 6 (Okayda puro), ambas documentadas em `CONFIGS-OTIMIZADAS.md`.
- O patch é a forma correta de compartilhar a build otimizada sem distribuir binários nem dados do jogo.
