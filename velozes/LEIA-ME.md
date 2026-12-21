# Velozes e Escamosos: abertura e vitória (cinema de feltro)

A app (passos-v2, `velozes/CinemaVelozes.js`) descarrega daqui SÓ as camadas da raça e do carro do jogador (~2-3 MB), como as danças. Sem OTA para trocar uma folha.

- Folhas 8x5 de 288x512, 8 fotogramas/s. `abertura` = 80 fotogramas (folhas 0 e 1), `vitoria` = 40 (folha 0).
- Camadas: `<clipe>-base-<k>.webp` (clipe original: Saurito verde, Supralagarto laranja), `<clipe>-pele-<raca>-<k>.webp` (só a pele pintada; vermelho, castanho, rosa, dourado, albino, salamandra), `<clipe>-carro-<modelo>-<k>.webp` (só a carroçaria pintada; rosinha, arescama7, escarger, skylizard). Folha e camaleão = sem camada de pele; Supralagarto = sem camada de carro.
- Som: `<clipe>.mp3`.
- Gerar com `ferramentas/velozes/cinema_velozes.py <clipe.mp4> <nome> <início_s> <duração_s> <pasta>` (passos-v2).
- **Ao refazer, subir `VERSAO` em CinemaVelozes.js**: a app guarda as imagens pelo endereço.
