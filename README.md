# audio-cpp (espelho)

Espelho dos binarios de [pingdotgg/audio.cpp](https://github.com/pingdotgg/audio.cpp) usados
pelo Nativve Studio para sintese de voz local.

O app baixa estes arquivos em runtime. O espelho existe para que o Nativve Studio continue
funcionando se o repositorio de origem mudar, mover ou apagar as releases.

## Conteudo

| Tag | Arquivos | Uso |
|---|---|---|
| t3-2026.12.19-signed | 6 bibliotecas por plataforma + dados do eSpeak-ng | motor de audio local |
| t3-2026.11.17 | 4 clipes de voz + NOTICE | vozes de referencia |

Os arquivos sao byte-a-byte identicos aos da origem e o SHA256 de cada um esta fixado no
codigo do Nativve Studio, que confere o hash depois de baixar.

## Licenca e atribuicao

O projeto de origem e de Copyright 2026 ShugoAI LLC, sob Apache License 2.0. A licenca
completa esta em LICENSE. Os clipes de voz derivam do LibriTTS-R (Koizumi et al., 2023),
sob CC BY 4.0, e o NOTICE que os acompanha deve ser preservado.

Este repositorio nao e afiliado ao projeto de origem: e apenas um espelho de distribuicao.
