# PEDÁGIO 400: Corrida contra o Relógio

Jogo de corrida contra o relógio da Luduranoficiall, jogável no navegador em um único `index.html`, sem instalar nada e sem nenhum pedido de rede: a camada visual é feita de fotografias e texturas reais embutidas no próprio arquivo (base64), a pista e as mecânicas são código (canvas 2D) e o som é sintetizado (WebAudio).

Nasceu da tradução da casa de um reel de corrida arcade no modo de pedágios contra o relógio (POST-18 da fila de projetos): a ideia de atravessar pedágios em sequência ganhando bônus de tempo virou um jogo 100% original. Nome, pista, textos e mecânicas são criação da Luduranoficiall; nada foi copiado de nenhuma franquia ou jogo existente. As imagens são fotografias de fontes livres (CC0 e Creative Commons com atribuição, créditos no fim deste arquivo), e o carro do jogador, o esportivo GT-400 do jogo, é a foto de um carro real com a placa substituída pela placa do jogo.

## A corrida

Você tem 70 segundos e uma rodovia inteira pela frente. São 7 pedágios e 4 trechos: rodovia rural com turbinas eólicas, floresta de pinheiros, túnel e a reta final na cidade ao entardecer. Complete 100% do percurso antes de o relógio zerar.

- Largada perfeita: o semáforo acende em sequência e uma agulha varre a barra de largada. Acelerar só no verde, com a agulha dentro da faixa verde, rende largada perfeita, com +2s de bônus e arrancada forte. Acelerar no vermelho queima a largada e o motor engasga.
- Pedágios que pagam tempo: cada praça de pedágio tem 3 cancelas e só uma está aberta, com o sinal verde e a cancela levantada. Passar pela verde soma +8 segundos no relógio. Bater numa cancela fechada quebra o ritmo e danifica o carro.
- Nitro que passa de 400 km/h: o medidor de nitro enche devagar, com ultrapassagens de raspão no trânsito e a cada pedágio. Com o nitro ligado, o GT-400 passa de 400 km/h, com chama azul no escapamento.
- Trânsito vivo: carros e caminhões lentos nas 3 faixas, reciclados ao longo da pista sem formar paredes impossíveis. Batida gera faíscas, dano acumulado e perda de velocidade máxima; dano alto solta fumaça.
- HUD completo: velocidade, relógio com barra de tempo, progresso em porcentagem, pedágios, dano e minimapa com os 4 trechos e a posição dos pedágios.
- Fim de jogo: ao zerar o relógio, a corrida acaba onde estiver; ao completar 100%, a tela de resultado mostra tempo, pedágios, velocidade máxima e dano, e o melhor recorde fica salvo no navegador.

## O jogo se explica sozinho (prompts contextuais)

Além da tela de abertura com todos os comandos, avisos estilo prompt de console aparecem no momento em que cada mecânica acontece pela primeira vez: como largar, o primeiro pedágio à frente, o nitro cheio, o primeiro carro do trânsito, a entrada de cada trecho (floresta, túnel e cidade), a saída da pista e o tempo acabando. Cada aviso diz o que está acontecendo e qual comando usar, com o texto adaptado para teclado ou toque.

## Comandos completos

Computador:
- W ou ↑: acelerar. S ou ↓: freio. A/D ou ←/→: dirigir.
- Shift (ou Espaço): nitro.
- P ou Esc: pausa. R: reiniciar a corrida. M: som ligado/desligado.
- Botões no canto da tela: pausa e som.

Celular (toque):
- Botões grandes na tela: ◀ ▶ para dirigir, ACELERAR, FREIO e NITRO.
- A largada usa o botão ACELERAR no mesmo esquema do semáforo.

## Como foi feito

Canvas 2D com renderização pseudo-3D por segmentos (técnica clássica de corrida arcade), em um único arquivo HTML sem dependências: cerca de 2.500 segmentos de pista com curvas e subidas. A camada visual é fotográfica: fundos panorâmicos reais por trecho (parque eólico, floresta de pinheiros, skyline ao entardecer), texturas fotográficas que rolam com o mundo no asfalto, na grama e no concreto do túnel e dos pórticos, fotos com fundo removido para o carro do jogador, os carros e o caminhão do trânsito, os pinheiros, as turbinas eólicas e as luminárias, e fachadas fotográficas com janelas acesas na cidade. Por cima das fotos entram o tratamento de clima: neblina por distância na cor de cada trecho, sombras no chão, luz de freio que acende ao fechar rápido, poeira ao sair da pista, grade de cor e vinheta por trecho e grão de filme leve. Os pórticos de pedágio usam textura de concreto e vidro real nas cabines, com cancelas que sobem e descem por faixa. Partículas de faísca e fumaça e som 100% sintetizado via WebAudio (motor, contagem, bônus, batida e raspão), sem nenhum arquivo de áudio.

As 20 imagens ficam embutidas em WebP/base64 dentro do próprio `index.html` (arquivo único de cerca de 2,7 MB): nada é buscado na rede ao abrir o jogo. O loop de renderização começa quando a página assenta, para a abertura ser leve em qualquer aparelho.

Limites honestos: é realismo fotográfico por texturas em um jogo web leve, o máximo viável dessa técnica, não um jogo AAA de console. Os elementos são fotos 2D sobre uma pista pseudo-3D; a turbina eólica é uma foto estática (girar um rotor fotografado de perfil pareceria falso); a física é arcade, feita para diversão e tensão contra o relógio, não simulação.

## Créditos das imagens (fontes livres)

- Fundos: parque eólico de Roscoe (Wikimedia Commons, CC BY-SA 4.0); Lago dos Artistas, Ergaki (Wikimedia Commons, CC BY 4.0); skyline de São Francisco na hora azul, foto de dllu (Wikimedia Commons, CC BY-SA 4.0).
- Texturas (ambientCG, CC0): Road012A (asfalto), Grass005 (grama), Concrete034 (concreto), Asphalt033 (teto do túnel).
- Fachadas: fachada noturna de Quebec com janelas acesas (Wikimedia Commons, CC BY-SA 4.0); fachada de vidro de Tóquio (Wikimedia Commons, CC0), também usada no vidro das cabines.
- Sprites: pinheiro Picea abies (Wikimedia Commons, CC BY-SA 3.0); turbina eólica de Green Holes Farm, geograph 6197149 (CC BY-SA 2.0); luminária "Street light 07092012" (Wikimedia Commons, CC BY-SA 3.0).
- Carro do jogador: foto "Porsche 911, 70 Years Porsche Sports Car, Berlin (1X7A3904)" (Wikimedia Commons, CC BY-SA 4.0), com a placa original coberta pela placa GT-400 do jogo.
- Trânsito: Ora Good Cat (Wikimedia Commons, CC BY-SA 4.0, com duas variantes de cor geradas no processamento); Nissan Note Aura (Wikimedia Commons, CC0, idem); caminhão baú Mazda Scrum (Wikimedia Commons, CC0).

## Testes

Suíte automatizada com Puppeteer (trabalho/teste.js, fora do repositório): 15 de 15 verificações no ar local com a camada visual fotográfica, incluindo corrida completa vencida pelo piloto automático de teste (7 de 7 pedágios na cancela verde, pico de 411 km/h), derrota ao zerar o relógio, recorde salvo, capturas dos 4 trechos e zero erros de console no desktop (1280x800) e no celular emulado (390x844, com botões de toque ativos). Sonda extra: largada perfeita com bônus de +2s e pausa/retomada pelo teclado, tudo verde. O Chromium headless renderiza por software, então fluidez em aparelho real tende a ser melhor que a do teste.

## Encomenda

Um jogo como este, feito sob encomenda para a sua marca (advergame, campanha ou treinamento), sai a partir de R$ 9.997 pela Luduranoficiall. Botão de WhatsApp dentro do próprio jogo e na vitrine: https://www.luduranoficiall.com/jogos
