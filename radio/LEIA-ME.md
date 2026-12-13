# Rádio do Saurito: músicas fora do OTA

As músicas novas do rádio da app ficam aqui (https://saurito.com/radio/) em vez de irem dentro do OTA.
A app toca-as diretamente daqui quando a pessoa as escolhe (precisa de internet; sem rede passa à seguinte).

Formato: mp3 96 kbps estéreo, 44,1 kHz, volume a -19 LUFS (igual às músicas que já vão na app).

Para pôr uma música nova:
1. `ffmpeg -i original.m4a -af loudnorm=I=-19:TP=-1.5:LRA=11 -ar 44100 -ac 2 -b:a 96k radio/nome.mp3`
2. Juntar aqui no site.
3. Acrescentar a linha em `radio.js` (ESTACOES, com `url`) na app: é só código, o OTA fica leve.

| Ficheiro | Música | Estilo |
|---|---|---|
| lagarto.mp3 | Lagarto do Asfalto | rap anos 90 |
| ninguem.mp3 | Ninguém Segura o Saurito | rock pesado anos 70 |
| escamas.mp3 | Escamas de Cor | rock psicodélico |

## Saurito FM: programação (13/12)

O rádio da app é uma **emissora** (andre 13/12): as músicas seguem-se sozinhas, o ⏭ salta uma música e, entre músicas,
entram **spots** (intervalos) e o **noticiário**, que não se saltam. Tudo vem de `radio/programacao.json`, por isso
**mudar este ficheiro muda o rádio de todos, sem OTA** (a app relê-o a cada 30 min; sem rede usa o último que leu).

```json
{
  "regras": { "musicasEntreIntervalos": 2, "noticiarioMinutos": 30 },
  "noticiarios": [ { "id": "jornal-2026-12-14", "titulo": { "pt-PT": "Jornal do Saurito", "pt-BR": "Jornal do Saurito", "en": "Saurito News" }, "audio": "jornal-2026-12-14.mp3", "dur": 95 } ],
  "spots": [ { "id": "spot-zig", "titulo": { "pt-PT": "ZIGANDO" }, "audio": "spot-zig.mp3", "dur": 13.17, "abre": "loja:zig" } ],
  "musicas": [ { "id": "nova", "nome": "Nome da Música", "estilo": "rock", "bpm": 120, "danca": "rock", "url": "nova.mp3" } ]
}
```

- **Spots**: tocam depois de cada `musicasEntreIntervalos` músicas, um de cada vez, pela ordem da lista. `abre` (opcional) faz o
  nome do spot na barra de cima virar botão: `loja:zig`, `loja:escama`, `loja:cauda`, `loja:pegada`, `fliperama`,
  `raspadinha` ou `plus`. Os 5 primeiros são o som dos anúncios da TV (`ffmpeg -i tv/anuncio-X.mp4 -vn` + a linha de baixo).
- **Noticiário**: só conta o **primeiro** da lista (a edição atual). Cada pessoa ouve cada edição **uma vez**, no fim da
  música que estiver a ouvir, e no máximo um noticiário a cada `noticiarioMinutos`. Edição nova = **id novo** e ficheiro
  novo (ex. `jornal-2026-12-14`), posta no topo da lista.
- **Músicas novas**: entram na rotação sem OTA. `id` não pode repetir o de uma música que já vem na app. `danca`:
  pulinhos, rap, funk, afro, piseiro, sertanejo, marcha, rock ou bossa. `estilo`: um dos `radio.estilo_*` da app (ou sem).
- Áudios sempre mp3 aqui na pasta `radio/` (só se aceitam https de saurito.com):
  `ffmpeg -i ORIGINAL -vn -af loudnorm=I=-19:TP=-1.5:LRA=11 -ar 44100 -ac 2 -b:a 96k radio/NOME.mp3`
  Um .wav do Suno de 20-36 MB fica ~2-3 MB. Para trocar um áudio, nome novo (`-v2`).
- `id` só com letras minúsculas, números e `-`. Entradas estragadas são ignoradas (não partem a app).
- Regras dos anúncios iguais às da TV: nada de política, religião nem marcas reais.
