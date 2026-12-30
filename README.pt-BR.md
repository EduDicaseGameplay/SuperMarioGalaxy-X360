# Super Mario Galaxy para Xbox 360

[English](README.md) | **Português**

Port nativo e não oficial de Super Mario Galaxy para o Xbox 360 (consoles RGH/JTAG). Não é um emulador: o programa do jogo é recompilado estaticamente e roda como um executável do Xbox 360.

**Situação: em desenvolvimento.** Versão atual: 0.3.2 (30 de dezembro de 2026). Ainda não há download.

## Capturas de tela

Feitas em um Xbox 360 real, na versão 0.3.0.

| | |
|---|---|
| ![Tela de título](screenshots/01-title.jpg) | ![Jardins do castelo](screenshots/02-castle-gardens.jpg) |
| ![Lago](screenshots/03-lake.jpg) | ![Festival das Estrelas](screenshots/04-star-festival.jpg) |
| ![Vídeo da história](screenshots/05-story-movie.jpg) | ![Vila dos Toads](screenshots/06-toad-town.jpg) |

## Recursos

- Imagem em 1280x720 nativo, com resoluções menores disponíveis no menu
- Meta de 60 FPS; em uma sessão de 8 minutos da versão 0.3.2 no console, a mediana foi de 59,9 FPS, com quedas abaixo de 55 só em carregamentos
- Controles e desenhos dos botões do Xbox 360, com botões configuráveis
- Giro e ponteiro do Wii Remote adaptados ao controle
- Inglês, espanhol, francês e português do Brasil
- Gravação, vibração e menu de configurações dentro do jogo

## Últimas mudanças

**0.3.2**
- Corrigida uma falha muito curta de som que se repetia a cada 47 segundos. Nenhuma falha durante o jogo na última sessão no console.

**0.3.1**
- Desempenho mais estável na área do castelo, agora a 60 FPS no console
- Som mais limpo, e os sons do alto-falante do Wii Remote agora saem na TV
- Imagem mais limpa nos vídeos da história e nas grades distantes
- Vibração refeita (ainda não confirmada no console)

## O que já foi testado

- **Em um console real (0.3.2):** da tela de título ao começo da Galáxia do Portal, sem travar.
- **Em um emulador (Xenia, 0.3.1):** as 116 missões abrem e rodam em testes automáticos curtos.
- O jogo ainda não foi testado do início ao fim.

## Arquivos do jogo

Este repositório não contém arquivos do jogo nem executável. O port usa a versão americana, e você precisará dos arquivos da sua própria cópia.

## Créditos

- [Petari](https://github.com/SMGCommunity/Petari): decompilação de Super Mario Galaxy, usada para nomes e formatos (CC0)
- sms_gx e sms_audio: base dos gráficos e do som, SoftwareAura LLC (MIT)
- mkdd-nx: base do leitor de vídeos, digdat0 (MIT)
- Aileron: fonte do menu de configurações (CC0)

Super Mario Galaxy pertence à Nintendo. Este projeto não tem ligação com a Nintendo nem com a Microsoft.
