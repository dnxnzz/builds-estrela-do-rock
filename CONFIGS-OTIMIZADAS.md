# Configs otimizadas (para compartilhar)

Estas são as configurações do `menu.ps1` que valem a pena divulgar. As demais (`rodar-*.ps1`) são testes descartáveis.

| Config | Nome | Status |
|---|---|---|
| 4 | **Juncão** | Melhor config do build avatarmanz modificado: ports 1/2/5/6/7 + `PLACED_ORDER=1` + `FILL_TITLE=2` + `LOOK_MS=100` + `STAGE_MS=500` + `LOD_CLAMP`. |
| 5 | **Okayda RX6600** | Config 4 + HUD (`PANEL=1`), `PIPELINE_BOOK=1`, `FRAME_INTERVAL_MS=16.667`, threads e limites de VRAM do fork Okayda, **no build avatarmanz modificado** (com patch deste pacote). |
| 6 | **Okayda PURO** | Build e switches exatos do fork `okayda157/Okayda` (commit `d2959c1`), sem misturar: `CARD_STEPS=1`, VRAM menor (2048 MB), anti-OOM, `VRAM_TARGET=78`, `VRAM_EVICT=85`, `POOL_KEEP=78`. |

## Build avatarmanz modificado (configs 4 e 5)

Aplicar `victory-otimizado.patch` na raiz do repo `avatarmanz/VIctory-7900XTX`:

```powershell
git apply victory-otimizado.patch
cargo build --locked --profile diag -p victory --features diagnostics
```

O patch contém exatamente 3 mudanças:

1. `descriptor/host.rs` — `VICTORY_LOD_CLAMP` (portado do Belobug): view com `ResourceMinLODClamp` mostra mip menor em vez de zeros.
2. `host.rs` — `VICTORY_VRAM_TARGET_PERCENT`, `VICTORY_VRAM_EVICT_PERCENT` e `VICTORY_VRAM_RESERVE_MB` (portados do Okayda).
3. `pool.rs` — `VICTORY_POOL_KEEP_PERCENT` (portado do Okayda).

## Build Okayda puro (config 6)

- Repo: https://github.com/okayda157/Okayda
- Commit: `d2959c13d164854f18cfb893618499b25b7a60df`
- Requer os DLLs do **Microsoft.Direct3D.D3D12 1.620.2** (NuGet) em `target\diag\D3D12\` — não incluídos aqui por licença.

## Não incluir no upload

- `target\` (builds, .pdb, milhares de arquivos)
- `logs\*` e `play-*.err` (dados derivados do jogo)
- `victory.toml` com caminhos locais
- `*.bak` / `*.bak2` (backups)
- `chat-*.out` / `chat-*.err` (vazios)
- qualquer arquivo da pasta do jogo

O repo `dnxnzz/testesgta` já contém o menu, o painel e a documentação atualizados — não precisa reenviar esses arquivos.
