# Radar no Mapa — vídeos

Arquivos originais dos reels do Radar no Mapa, um por pasta de data (`AAAA-MM-DD/`).

## Pacote de cada post (para quem agenda Instagram + Página no Meta Business Suite)

Cada post aprovado fica numa pasta própria: `AAAA-MM-DD/HHhMM_nome/`

| Arquivo | O que é |
|---|---|
| `video.mp4` | Vídeo ORIGINAL, sem marca d'água. Usar este, nunca baixar de outra rede. |
| `capa.jpg` | Capa do reel. |
| `legenda.txt` | Legenda pronta, copiar sem alterar. |
| `post.json` | Horário, aviso INMET conferido, título, destinos e rótulo de IA. |
| `PRONTO` | Só existe quando o post foi conferido e aprovado. **Sem `PRONTO`, não agendar.** |

### Regras para agendar no Business Suite
- Destino: Instagram @radarnomapa + Página do Facebook "Radar no Mapa", juntos, como Reel.
- NUNCA a Página "Reveravit" nem o perfil pessoal.
- Rótulo de IA ligado. Sem localização.
- Horário = `horario` do `post.json` (America/Sao_Paulo).
- Não ativar compartilhamento automático de posts/reels do Instagram para o Facebook.
- TikTok e YouTube NÃO são feitos no Business Suite (vão pelo Buffer).
- Se `post.json` tiver `"cancelado": true`, não agendar (ou apagar o agendamento).

Link direto de um arquivo:
`https://raw.githubusercontent.com/rafaelnicolozi-hub/radar-no-mapa-videos/videos/AAAA-MM-DD/HHhMM_nome/video.mp4`
