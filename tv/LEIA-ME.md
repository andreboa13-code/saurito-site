# Saurito TV (a TV da sala na app)

A app lê `https://saurito.com/tv/lista.json` sempre que alguém abre a TV. Para pôr um vídeo novo **não é preciso OTA**:

0. **Sem selo da Play** (andre 28/11): na TV ninguém precisa de instalar a app. Fazer a versão TV com `redes/videos/tv-saurito/montar-tv.py` (pasta do projeto): abertura "TV Saurito" + vídeo sem o selo + fecho "TV Saurito". Já faz os passos 1 e 2.
1. Comprimir o vídeo vertical para 540x960 (fica 1-13 MB):
   `ffmpeg -i ORIGINAL.mp4 -vf "scale=540:960,fps=30" -c:v libx264 -profile:v main -preset slow -crf 27 -maxrate 1400k -bufsize 2800k -pix_fmt yuv420p -c:a aac -b:a 96k -movflags +faststart tv/NOME.mp4`
2. Capa: `ffmpeg -ss 3 -i ORIGINAL.mp4 -frames:v 1 -vf scale=270:480 -q:v 5 tv/NOME.jpg`
2b. **Ao trocar um vídeo, usar SEMPRE um nome novo** (ex. `-v2`, `-v3`): a app guarda os vídeos no telemóvel pelo endereço e continuaria a mostrar a versão antiga.
3. Acrescentar uma linha em `lista.json` (a ordem da lista é a ordem na TV), **com `dur`** = duração em segundos:
   `ffprobe -v error -show_entries format=duration -of csv=p=0 tv/NOME.mp4`. Com `dur` em todos, a TV é um canal **ao vivo**
   (corre pelo relógio e quem liga apanha a meio). Se faltar um `dur`, a TV volta a começar do início.
3b. **Novidades primeiro** (30/11): pôr `"novo": "AAAA-MM-DD"` (dia em que entra) nos vídeos e anúncios novos e pôr os vídeos
   novos no TOPO da lista. Quem ainda não os viu vê-os primeiro ao ligar a TV (até 3 vídeos, do mais novo para o mais antigo;
   anúncios novos primeiro nos intervalos) e depois entra no canal ao vivo. Deixa de contar como novo 14 dias depois.
   Mudar a data `novo` faz o item voltar a estrear para todos. Precisa da app com o PR "TV: novo primeiro" (OTA).
4. Juntar no `main`. O GitHub Pages publica em ~1 minuto.

Anúncios (intervalos, desde 29/11): lista `anuncios` em `lista.json`. Entre cada vídeo passa 1 anúncio (rodam). Cada um tem
`dur` e `abre` (o que o botão do anúncio abre na app): `loja:zig`, `loja:escama`, `loja:cauda`, `loja:pegada`, `fliperama` ou
`raspadinha`. Outros valores são ignorados (botão não aparece). Só coisas do jogo pagas com moscas, nunca o Plus nem dinheiro real.
Campanhas de utilidade pública (`campanha-*`, sem `abre`, sem botão): mensagens boas da vida real (ir a pé, água, lixo).
Nada de política, religião nem marcas reais. Gerador: `anuncio_campanha.py`.
Geradores: `redes/videos/tv-saurito/anuncios/` (pasta do projeto).

Regras: vídeos do Saurito (peluche, ou clipes de música aprovados pelo andre); nunca o selo nem o fecho da Play; ficheiros .mp4 até ~15 MB (o GitHub recusa >100 MB e cada visualização gasta dados a quem vê). Máximo 30 vídeos na lista.
