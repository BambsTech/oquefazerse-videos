# O Que Fazer Se — fila de postagem do Instagram

- `fila.json`: episódios na ordem de postagem. `postado` fica `null` até o vídeo ir pro ar.
- `capas/`: capa (JPEG) de cada episódio, campo `capa` no item da fila.
- `videos/`: os .mp4 esperando a vez. Depois de postado, o arquivo é apagado daqui (o Instagram guarda a cópia dele).

## Rotina diária (feita pelo agendamento)
A rotina NÃO escreve no repositório (ela não tem permissão de push). Ela descobre o que já foi postado pelo histórico do Windsor (`get_action_history`, campo `video_url`). A sessão de produção atualiza `fila.json` e apaga os arquivos postados depois.

1. Pegar o primeiro item de `fila.json` com `postado: null`.
2. Link do vídeo: `https://raw.githubusercontent.com/BambsTech/oquefazerse-videos/main/videos/<arquivo>`.
3. Postar como Reels na conta `oque_fazerse` (Windsor: `instagram_create_video_post`, conta `17841410921975688`), com `legenda` como caption, `is_ai_generated: true`, `share_to_feed: true` e `cover_url` = `https://raw.githubusercontent.com/BambsTech/oquefazerse-videos/main/capas/<capa>` (se o item tiver `capa`).
4. Se deu certo: preencher `postado` (data) e `instagram_id`, apagar o .mp4 de `videos/`, commit e push na `main`.
5. Se a fila acabou, não postar nada.

Episódio novo: colocar o .mp4 em `videos/`, a capa em `capas/` e adicionar o item no fim de `fila.json`.
