# Danças do Saurito (dança com fato na app)

A app descarrega daqui as folhas de fotogramas das danças (só as da raça do Saurito do jogador), como a TV.
Só a `festa` vai dentro da app (funciona sem internet); todas as outras vêm desta pasta. **Sem OTA** para trocar uma folha.

- Nome: `<danca>-<raca>.webp`, raças: folha, vermelho, castanho, rosa, dourado, albino.
- Gerar com `ferramentas/danca/folhas_danca.py <clipe.mp4> <danca> <repo>` (repo passos-v2): 10x10 fotogramas de 240x264,
  10 por segundo, fundo magenta recortado, pele pintada por raça. O script imprime pés/topo/centro.
- **Dança nova** = pôr as 6 folhas aqui E acrescentar a linha `MEDIDAS` em `DancaFato.js` (app). Sem a linha a app não a usa.
- **Ao refazer uma folha, usar um nome novo** (ex. `d1b`) ou subir `VERSAO` em DancaFato.js: a app guarda as imagens pelo endereço.

Salamandra (`*-salamandra.webp`, 13/12): preta mate com bolinhas amarelas na cabeça, tirada da folha verde por `ferramentas/danca/pintar_salamandra.py` (passos-v2).
