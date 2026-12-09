# aura-atualizacoes

Atualizações online do app AURA (Missão Marte · 60 Minutos Escape Game).

O app instalado nos computadores das salas consulta este repositório, baixa a versão nova do conteúdo (telas, falas e sons) e aplica sozinho quando o jogo está parado na tela de espera.

| Pasta | Sala | Arquivos |
|---|---|---|
| `sala1/` | Sala 1 · Marte | `latest.json` (versão atual, arquivo e soma de verificação) e `aura-sala1-<versão>.zip` |
| `sala2/` | Sala 2 · Nave | `latest.json` (mesmo formato) e `aura-sala2-<versão>.zip` |

Não edite os arquivos à mão: eles são gerados pelo script `scripts/publicar.sh` do projeto de cada app. Cada sala só lê a própria pasta, então as duas não se misturam.
