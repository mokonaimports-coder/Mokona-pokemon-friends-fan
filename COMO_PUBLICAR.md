# Como publicar a mesa e gravar as tags NFC

Tudo em português. Versão de teste.

## Parte 1 · Publicar no Netlify (grátis)

1. No computador, abra https://app.netlify.com/drop (Netlify Drop). Se pedir conta, crie uma grátis.
2. Arraste o arquivo **nfc-site-netlify.zip** para a área indicada. Se preferir, descompacte antes e arraste a **pasta** com os arquivos (index.html, mesa.html e as fichas 3-1-026 a 3-1-034).
3. Espere terminar. O Netlify mostra o endereço do site, algo como `https://nome-qualquer.netlify.app`.
4. Abra esse endereço no Chrome do Galaxy. Deve aparecer a lista de fichas com o botão da **Mesa** no topo.
5. Anote o endereço. Ele entra nas tags: `https://SEU-SITE.netlify.app/3-1-032.html`

Dica: no celular, abra o site e use o menu do Chrome › "Adicionar à tela inicial", para abrir a mesa como um app.

## Parte 2 · Gravar a URL de cada ficha no adesivo NTAG213 (NFC Tools, Android)

1. Instale o app grátis **NFC Tools** (da wakdev) na Play Store.
2. Ligue o NFC: Configurações › Conexões › NFC.
3. Abra o NFC Tools e toque em **Gravar** (Write).
4. Toque em **Adicionar um registro** (Add a record).
5. Escolha **URL / URI**.
6. Escolha o começo `https://` e digite o resto do endereço da ficha. Exemplo para o Squirtle:
   `SEU-SITE.netlify.app/3-1-032.html`
7. Toque em **OK**. Confira se aparece o registro de URL.
8. Toque em **Gravar** e encoste o adesivo na parte de trás do celular, perto do meio/topo, até aparecer "Gravação concluída".
9. Repita para cada tag, trocando só o número:

| Tag | Pokémon | Final da URL |
|---|---|---|
| 3-1-026 | Bulbasaur | /3-1-026.html |
| 3-1-027 | Ivysaur | /3-1-027.html |
| 3-1-028 | Venusaur | /3-1-028.html |
| 3-1-029 | Charmander | /3-1-029.html |
| 3-1-030 | Charmeleon | /3-1-030.html |
| 3-1-031 | Charizard | /3-1-031.html |
| 3-1-032 | Squirtle | /3-1-032.html |
| 3-1-033 | Wartortle | /3-1-033.html |
| 3-1-034 | Blastoise | /3-1-034.html |

10. Para conferir: no NFC Tools, aba **Ler**, encoste a tag. Deve aparecer o registro de URL com o número certo.

## Parte 3 · Usar na mesa

1. Abra `https://SEU-SITE.netlify.app/mesa.html` no Chrome.
2. Toque em **📡 Ler tag** do Jogador 1 e encoste a tag dele. O Chrome pode pedir permissão para usar o NFC: aceite.
3. Faça o mesmo para o Jogador 2.
4. Se não ler, use o seletor de número da tag de cada lado.

Observações:
- Fora da mesa, encostar a tag com o celular (NFC ligado, Chrome fechado ou em segundo plano) abre a ficha daquele Pokémon direto.
- Com a mesa aberta, a leitura fica com a mesa e não abre outra página.
- iPhone não tem Web NFC no navegador: use o seletor.
- A mesa procura o número no formato `3-1-032` dentro do que está gravado. Por isso grave a URL da ficha, com o número no nome do arquivo. Maiúsculas, `http://` ou um `#` no fim não atrapalham.

## Mesa v0.6 · escanear as tags na mesa

1. Abra https://frienda-fan-mokona.netlify.app/mesa.html no Chrome do Galaxy (Android). A mesa abre vazia.
2. Em cada lado, toque em **Escanear** e encoste a tag nas costas do celular. O Pokémon aparece naquele lado.
3. Se o Chrome pedir permissão de NFC, toque em **Permitir**. O NFC do celular precisa estar ligado.
4. Quando os dois lados tiverem Pokémon, a partida começa. Para trocar um Pokémon (nocaute ou evolução), toque em **Trocar** e escaneie a outra tag.
5. Sem NFC (PC, iPhone): toque em **Escolher sem NFC** e escolha na lista. Também dá para abrir direto com `mesa.html?p1=3-1-032&p2=3-1-029`.

## Mesa v0.7 · evolução obrigatória pela tag
- Quando o XP de um Pokémon que ainda tem evolução enche (4 nas famílias de 3 formas), o lado dele fica cinza e travado logo depois do Fechar turno, com o aviso "Escaneie a evolução!" e o nome da evolução.
- Toque em Escanear no aviso e encoste a tag da evolução. A tag certa evolui (dano mantido, +2 de cura, XP 0) e destrava o lado. Tag errada mostra erro e o lado continua travado.
- Sem NFC: "Escolher sem NFC" no aviso oferece só a evolução certa.
- Formas finais (Blastoise, Charizard, Venusaur) nunca travam.
- O botão antigo "⭐ Evoluir" foi tirado.

## Mesa v0.8 · evolução só no começo do seu turno
- Quando o XP enche (depois do Fechar turno), o lado mostra o selo "⭐ Pronto pra evoluir", mas não trava durante o turno do oponente. Nesse período nenhuma tag evolui esse lado.
- No começo do turno do dono, o lado fica cinza e travado com "Escaneie a evolução!" até escanear a evolução certa.
- Evoluir não gasta a ação do turno: depois de evoluir ainda dá para usar um golpe ou DEF e fechar o turno.
- O Desfazer nunca desfaz a evolução. O oponente também não consegue desfazer o Fechar turno que deixou o outro lado pronto.

## Mesa v0.9 · visual B2 (retrô pixel arredondado)
- Visual novo: cartões arredondados, barras de HP/XP em pixel, símbolo do tipo (estilo 1B) só no círculo do Pokémon e no botão do Especial. Golpes livres mostram só o nome, em uma linha.
- Painel do dado enxuto: depois do golpe mostra só o número do d6 e **ACERTOU** ou **ERROU** (sem texto do que o golpe faz, isso fica nas fichas de golpe). Ficam um botão curto "Aplicar N" (quando precisa aplicar o dano) e uma linha pequena de aviso do jogo.
- Fonte: **Pixelify Sans** (licença SIL OFL 1.1, uso livre, pode ser publicada junto). Ela vem do próprio site, na pasta `fonts/`.
- **Ao publicar, suba a pasta `fonts/` junto com `mesa.html`** (arquivos `PixelifySans-VariableFont_wght.ttf` e `PixelifySans-OFL.txt`). Sem ela a mesa funciona, mas com uma fonte comum.
- Sem sons e sem efeitos animados ainda. O comportamento de jogo é o mesmo da v0.8.

## Mesa v0.9.1 · ajuste para a tela do celular
- Corrigido o bug em que, na tela real do celular (mais baixa por causa das barras do Chrome e do Android), o dado, a Energia e o Status ficavam espremidos e os avisos apareciam por cima deles.
- Os tamanhos agora acompanham a altura da tela. Cada metade cabe na sua metade da tela, sem sobreposição.
- Os avisos (ex.: "Turno fechado: +1 XP", "Evoluiu para...") ficam em UMA linha fixa pequena, logo acima de Tipo +1 / Fechar turno. Se o texto for longo, ele é cortado com "...".
- O selo "Powered by Netlify" é escondido por CSS na página (é um selo que a Netlify injeta no plano grátis e ficava por cima do Fechar turno).

## Mesa v1.0 · rodada secreta
1. Não existe mais "vez do J1/J2": os dois escolhem o golpe ao mesmo tempo, em segredo.
2. Toque no golpe e em ✔ Confirmar → aparece "✔ PRONTO" (o golpe fica escondido). Dá para tocar em "↶ Mudar escolha" antes de revelar.
3. Quando os dois estão prontos, aparece o botão grande "REVELAR!" no meio.
4. Ordem: DEF (e Retrair) primeiro; depois quem tem mais setas; empate → cada um rola um d6 (empate rola de novo).
5. Cada ação aparece grande no meio da tela por 2,5 s (2 cópias, uma para cada lado). Toque para pular.
6. O dano entra sozinho. Quem desmaia antes de agir não age.
7. Fim da rodada: +1 energia (máx. 4) e XP (+1 sempre, +2 se atacou, +1 se tomou dano).
8. Trocar um Pokémon vivo gasta a ação da rodada. Trocar um desmaiado é grátis.
9. "Turno" nos efeitos dos golpes agora quer dizer "rodada".

## Mesa v1.0.1 · aviso de lado
1. Na revelação, o golpe aparece em UM cartão grande só, no centro, de comprido (paisagem), girado 90° no sentido horário.
2. Os dois jogadores leem de lado, inclinando a cabeça para a direita.
3. Continua: toque para pular, ou passa sozinho em 2,5 s.

## Mesa v1.0.2 · aviso menor
1. O aviso da revelação continua sendo um cartão só, de comprido (girado 90° no sentido horário), mas menor: cerca de metade da altura da tela.
2. Só 3 linhas: quem usou (ex.: "J2 · Charizard"), o golpe e o resultado (dado pequeno, ✔ ACERTOU ou ✖ ERROU, "−2 vida" ou o efeito curto).
3. Sem contador e sem "toque para continuar". Tocar ainda pula.
4. Entra suave (0,15 s) com fundo mais claro. Passa sozinho em 3 s.

## Mesa v1.1 · faixa do meio
1. Na revelação, cada golpe aparece numa faixa no meio da tela (de lado, como antes): elemento num canto, nome do golpe no centro e o jogador no outro canto. J1 é azul, J2 é laranja, e a faixa tem a cor do tipo do golpe. A DEF usa um símbolo cinza provisório.
2. A faixa mostra só o nome do golpe e o jogador. O J1 entra por baixo (direita, de lado) e o J2 por cima (esquerda, de lado).
3. Depois da faixa vem uma pausa de 1,5 s e só então o resultado: o dano aparece como número (ex.: "−3") e **só nesse momento a vida baixa**. Se errar, aparece "✖ ERROU". O painel do dado continua mostrando só o número e ACERTOU/ERROU.
4. DEF: na pausa a ficha de quem usou a DEF fica blindada (placas de metal). O ataque do oponente vem normal e, ao bater, aparece "✖ BLOQUEADO" sem dano. Depois a blindagem some.
5. Golpes de status (sem dano) mostram uma etiqueta curta na ficha de quem usou.
6. Se o 1º golpe derruba o outro Pokémon, o 2º golpe é cancelado ("desmaiou e não age").
7. Toque na tela pula para a próxima etapa (faixa → pausa → resultado).
8. Os tempos dá para mudar na URL, para testar: `mesa.html?banner=2500&pausa=1500&res=1500` (em milissegundos).
9. Ainda sem sons e sem tremor de tela. Eles entram no próximo passo.

## Mesa v1.1.1 · pausa curta
1. A pausa entre a faixa e o resultado passou de 1,5 s para 0,5 s (cada golpe fica mais rápido). A faixa (2,5 s) e o resultado (1,5 s) continuam iguais.
2. Os tempos ainda dá para mudar na URL: `mesa.html?pausa=500` (em milissegundos).

## Mesa v1.2 · fichas de lado
1. O conteúdo das duas fichas (nome, HP, XP, energia, golpes, dado, status e o "−3" / "✖ ERROU") fica girado 90° no sentido horário, igual à faixa de ataque. Com o celular deitado, tudo lê no mesmo sentido.
2. Os blocos de energia agora são quadrados: 4 blocos em 2x2, do maior tamanho que cabe na caixa, centralizados.
3. A barra do meio (Rodada, chips, versão e aviso) continua em pé, como antes.
4. O resto é igual à v1.1.1 (pausa de 0,5 s, faixa, DEF blindada).

## Mesa v1.3 · sons e tremor
1. Sons nos momentos certos: acerto em 3 níveis pelo dano (1–3, 4–6, 7+), erro, metal da DEF (na pausa, quando a blindagem aparece) e bloqueio ("✖ BLOQUEADO"). Os 6 mp3 vão junto, na pasta `sons/` (é preciso publicar a pasta inteira, com `mesa.html`).
2. Tela treme só nos acertos, mais forte quanto maior o dano (200–400 ms). No celular que suporta, também vibra. Erro e bloqueio não tremem.
3. Golpes de status (sem dano) ficam sem som; o número/etiqueta amarela já avisa.
4. O áudio é carregado antes e liberado no primeiro toque na tela (regra do celular). Se o som não sair no primeiro golpe, toque uma vez em qualquer lugar.
5. Botão 🔊/🔇 pequeno na barra do meio (ao lado do chip do J1). Fica salvo no aparelho.
6. Quem usa "reduzir movimento" no celular não vê o tremor (continua ouvindo e sentindo a vibração).

## Mesa v1.4 · caixa de HP e XP
1. A parte de cima de cada ficha agora tem a caixa nova: símbolo do tipo e nome do Pokémon, etiqueta escura J1/J2 (com um toque bem leve da cor do jogador) e a barra de HP com a aba escura "HP" e números como 7/9. A faixa azul da lateral não existe mais.
2. Embaixo da caixa fica o degrau inclinado com a barra fina de XP, a etiqueta vermelha "XP" e números como 2/4 (forma final mostra "final").
3. A caixinha de status fica numa camada ATRÁS da caixa. Quando o Pokémon ganha um efeito (queimando, envenenado, precisão, confuso, sem ação etc.), ela desliza para a direita em 0,3 s e fica encostada na caixa, com o ícone e o nome em português. Quando o efeito acaba, ela volta para trás da ficha.
4. Se houver vários efeitos, a caixinha mostra o MAIS RECENTE e um selo "+N" com quantos outros estão ativos. A linha de chips embaixo continua listando todos.
5. A caixa acompanha a ficha (girada 90°), então "direita" é para baixo na tela do celular em pé.
6. Os botões + e − de vida continuam, agora no fim da barra de HP. A vida ainda só cai na fase de resultado. XP e evolução não mudaram.
