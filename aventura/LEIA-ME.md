# Aventuras do Saurito: folhas de fotogramas

Folhas 10x10 (240x264 por fotograma, 10 fps) da app (AventuraFato.js), uma por raça:
- `partir-<raça>.webp`: acena e sai a andar (o regresso usa a mesma folha ao espelho).
- `mochila-<raça>.webp`: tira a mochila, abre e mostra a bolsinha.

Geradas com `ferramentas/danca/folhas_danca.py` (repo passos-v2) a partir dos vídeos do Gemini, `FOLGA=1.25`.
Se uma folha for refeita, subir `VERSAO` em AventuraFato.js.

## Passeio na rua (2 dez)
- `andar-<raça>.webp`: fato de passeio (boné, t-shirt, ténis), de perfil a andar no sítio. Ciclo 17-94.
- `parar-<raça>.webp`: abranda, vira-se de frente (30-59) e espera (60-75).
Usadas pela cena da rua quando o jogador anda (PasseioRua.js / RuaFundo.js na app). Mesmo script, `FOLGA=1.25`.

## Velhinhos no passeio (6 dez)
- `andar-velho-<ele|ela>-<raça>.webp` e `parar-velho-<ele|ela>-<raça>.webp`: velhinho de bengala (ele com barbicha, ela com batom) para as fases velhas.
Gerados com `folhas_danca.py` (`FOLGA=1.25`), depois `recentrar.py` e `pintar_velho.py` (repo passos-v2, ferramentas/danca).
- `partir-velho-<ele|ela>-<raça>.webp`: o velhinho de explorador acena, vira-se e sai a andar de bengala (aventura).
- `mochila-velho-<ele|ela>-<raça>.webp`: o velhinho chega da aventura, tira a bolsinha do bolso do colete e mostra-a (bengala sempre na mão).

Salamandra (`*-salamandra.webp`, 13/12): preta mate com bolinhas amarelas na cabeça, tirada da folha verde por `ferramentas/danca/pintar_salamandra.py` (passos-v2).
