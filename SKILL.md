---
name: personagem-2d-animada
description: Método completo pra criar uma personagem 2D que se mexe (estilo Live2D ou VTuber), do primeiro desenho até ela funcionando num app. Cobre arte e pedidos pro gerador de imagem, separação em camadas, montagem no Live2D Cubism, física de cabelo e roupa, poses, roupas, gestos, conferência no olho, exportação e cópia de segurança com volta testada. Use sempre que a pessoa falar em personagem animada, avatar 2D, VTuber, Live2D, Cubism, rig, PSD em camadas, .cmo3, .moc3 ou física de cabelo, e também quando ela reclamar que a personagem está parada, com cotovelo quebrado, manga cortada, cabelo duro, mão flutuando ou com cara de adesivo, mesmo que não cite nenhum programa.
---

# Personagem 2D animada

Esta skill leva uma personagem do primeiro desenho até ela viva dentro de um app: respira, pisca, olha, gesticula, troca de roupa e muda de pose.

Ela nasceu de um projeto real, com uma personagem de corpo inteiro e 13 roupas rodando no navegador. Cada regra diz de onde veio:

- **(feito)**: aconteceu com a gente, como acerto ou como erro.
- **(lido)**: está no manual oficial ou em outro projeto, e nós não testamos.
- **Sem marca**: é recomendação nossa, sem teste direto.

Teste numa cópia o que não tiver a marca (feito). Se contar o resultado pra alguém, mantenha essa diferença.

## Limites que valem em todos os passos

- A arte é original ou de quem pediu. Não copie personagem conhecida nem peças dos modelos de amostra do Live2D.
- Não use rosto ou voz de gente real sem a autorização dela.
- Nada sexualizado.
- Defina a idade da personagem antes do primeiro desenho, e faça ela parecer a idade que tem. Um gerador de vídeo pode recusar até cena comum quando fica em dúvida (feito).
- Se o gerador de imagem recusar um pedido, pare e conte. Trocar palavras pra enganar a trava não é conserto.
- Baixar, pagar, criar conta, apagar e publicar dependem do sim de quem pediu.

## Antes de começar: cinco decisões

Pergunte só o que ainda não estiver claro. O que faltar, decida pelo padrão e avise.

| Decisão | Por que muda o trabalho | Padrão |
|---|---|---|
| Onde ela vai viver: app, live ou vídeo | Define o formato final e o peso | App no navegador |
| Corpo inteiro ou meio corpo | Corpo inteiro pede pernas, pés e mais poses | Meio corpo na primeira personagem |
| Quantas roupas e quais gestos | Cada manga pode precisar do próprio braço | Uma roupa e dois gestos |
| Quais poses além de em pé | Sentar e deitar pedem desenho novo | Só em pé |
| Quem aprova, e o que não pode mexer | Evita refazer movimento de que a pessoa não gosta | Quem pediu aprova cada parte |

Confira também o que já existe: um gerador de imagem em que a pessoa já entrou, um programa que abra PSD, o Cubism e um lugar pra ver a personagem rodando. Sem acesso ao computador dela, entregue os pedidos de imagem, a lista de camadas e o passo a passo pra ela montar.

## Escolha do caminho

O Cubism Editor é a base recomendada, porque guarda um projeto que dá pra editar depois. A próxima manga, o próximo gesto e o próximo conserto dependem disso.

| Caminho | Quando faz sentido | O que pesa contra |
|---|---|---|
| **Cubism Editor** (feito) | Personagem que vai crescer, com roupas e poses | É manual, e a versão grátis tem limites |
| **image2live2d** (rodou só na amostra do próprio programa) | Ver rápido se umas camadas funcionam | O arquivo editável do Cubism ainda é experimental, e nós não abrimos |
| **image-to-live2d** (lido) | Uma ilustração só, em pé, com gestos prontos | Não gera projeto editável; sentada, de lado e manga comprida saem piores |
| **psd2live** (lido) | Montar a partir de um PSD bem separado | O próprio projeto manda conferir no programa de destino |

Se for usar a versão grátis do Cubism, planeje dentro dos limites dela antes de desenhar: 100 malhas, 30 controles, 50 deformadores e uma textura de 2048. Passou disso, o arquivo não salva (lido). Dá pra fazer bastante coisa aí dentro: um dos projetos creditados no fim coube em 90 malhas e 30 controles. A nossa, com 13 roupas, não coube (feito). O teste da versão paga dura 42 dias, então decida cedo se vai ficar na grátis ou pagar (lido).

## Passo 1: desenho

1. Aprove **uma folha de frente** antes de qualquer outra coisa: corpo na pose neutra, braços soltos do corpo, mãos vazias, fundo liso que contraste com o cabelo.
2. Guarde essa folha como verdade. Rosto, proporção e traço de tudo que vier depois são comparados com ela.
3. Peça ao gerador **só o que falta**, sempre junto da folha aprovada: um braço, um par de pernas, um cabelo de costas. Foi assim que a pose sentada saiu, primeiro numa roupa e depois nas outras 12 (feito).
4. Mude uma coisa por pedido. Se o rosto ou a gola mudarem junto, fique com os originais e aproveite só a peça nova (lido).
5. Olhe os objetos entre um desenho e outro. Num gesto nosso, o sanduíche entrava pão de forma e saía hambúrguer (feito).

Modelos de pedido, pra adaptar:

> **Peça que falta:** "Use a imagem anexada como referência fixa. Desenhe só [o braço direito, do ombro aos dedos, com a manga desta roupa], na pose [segurando um copo]. Mesmo traço, mesma luz, mesmas cores e mesmo tamanho. Fundo liso [cor]. Não redesenhe o rosto nem o resto do corpo."

> **Pose inteira:** "A mesma personagem da imagem anexada, [deitada de lado]. O cabelo cai com o peso na direção do travesseiro, o tecido dobra onde o corpo encosta, e há sombra no ponto de apoio. Mesmas cores e mesmo traço."

## Passo 2: separar em camadas

A pergunta que guia o corte é: **o que aparece quando esta peça sair do lugar?** Pinte o que estiver escondido antes de montar.

- **Braço em três peças:** braço, antebraço e mão, com sobra e borda macia na emenda. Peças que só se encostam abrem fresta no cotovelo (feito).
- **Manga inteira:** complete a manga por trás do tronco. A nossa foi recortada na curva do corpo, e o defeito apareceu em todas as roupas (feito).
- **Cabelo em raiz, meio e ponta:** é o que deixa a ponta chegar depois (feito).
- **Rosto:** olho, íris, cílios, sobrancelha, boca e interior da boca separados, com a testa pintada por trás da franja.
- **Mão que segura:** palma atrás, objeto no meio, dedos na frente (lido). A mão fechada é outro desenho. Com a mão aberta, o objeto parece flutuar (feito).
- **Sombra junto com a peça** que faz a sombra, senão ela fica pra trás no movimento (lido).
- **Nome que diz peça e lado,** como `braco_esq_antebraco`. O conserto de depois começa por achar a peça.

## Passo 3: montar no Cubism

Ordem que evita retrabalho:

1. Importe o PSD e gere as malhas. Refine à mão onde dobra: cotovelo, punho, boca e pálpebras.
2. Use a geração automática de deformadores e de movimento do rosto como rascunho. Ela funciona melhor com personagem humana, em pé e de frente (lido). Depois confira peça por peça se cada uma ficou no grupo certo.
3. Faça a cabeça virar e inclinar, com os olhos e a boca acompanhando.
4. Faça piscar, falar e respirar.
5. Cole as emendas com **Glue**. Ele prende os pontos sobrepostos de duas malhas, e foi o que resolveu o nosso cotovelo (feito). Tire a cola antes de editar a malha, senão a forma pode estragar (lido).
6. Só então faça os gestos, e por último a física.

Regras de montagem:

- **Use sempre os mesmos nomes de controle.** Três versões da nossa personagem saíram da mesma base, e o mesmo código de toque funcionou nas três (feito).
- **Pés e quadril firmes.** O movimento cresce de baixo pra cima, senão ela parece escorregar no chão (feito).
- **Tronco e roupa acompanham a respiração de leve, sem quicar.** Movimento demais no corpo distrai e parece defeito (feito).
- **Troca de braço rápida.** Numa troca lenta, as duas mãos aparecem ao mesmo tempo. Isso aconteceu com a gente ao erguer o braço (feito).
- **Personagem secundária pode ser simples.** Um dos modelos oficiais de amostra tem 21 controles, e mesmo assim tem 6 movimentos de descanso (lido).

## Passo 4: física

1. Acerte o gesto primeiro e ligue a física depois. Assim dá pra saber quem causou o defeito.
2. Prenda a raiz e solte a ponta. No cabelo, separe o balanço de lado do balanço de subir e descer (feito).
3. Na roupa, só a borda solta se mexe: barra da saia, laço, cordão, capuz, tampa de bolso. Cós, ombro e pele não saem do lugar. Roupa justa não ganha física (feito).
4. Meça quanto tempo a peça leva pra parar. A nossa franja levava até 2,9 segundos. Baixamos pra 0,9, e foi aprovada na hora (feito).
5. Não deixe a saída da física passar do limite do controle, senão a mecha trava com tranco. O manual manda ajustar perto de 100%, e um dos projetos trabalha abaixo de 80% (lido).
6. Compare a mesma virada com a física desligada e ligada. Se a ponta balançar duas vezes, o gesto e a física estão mexendo na mesma mecha (lido).

## Passo 5: vida, gestos, roupas e poses

**Parada viva.** Respirar e piscar é o mínimo. Some olhar em volta, mãos com gestos pequenos e cabelo com atraso (feito). Pra não parecer repetição, sorteie entre vários movimentos e misture ondas lentas de tempos diferentes, de 3 a 6 segundos (lido).

**Atuar rende mais que polir.** Numa cena de um minuto, a nossa ficou de braços caídos em 29 de 30 quadros, mesmo com o corpo já muito bem acabado. O que deu vida foi ligar um gesto ou um olhar a cada fala (feito).

**Roupas.** Todo gesto de braço precisa da manga de cada roupa. Sem isso, sobe um braço nu e a manga vazia fica pendurada. Desligar o gesto nas roupas difíceis esconde o defeito, mas tira vida dela (feito). Teste cada roupa com cada gesto.

**Poses.** Escolha pelo uso:

| Situação | Como fazer | Limite |
|---|---|---|
| Ela fala ou fica bastante tempo na pose | Montagem própria, com pernas e braços daquela pose (feito) | Dá trabalho em cada roupa |
| Cena curta e sem fala: de costas, deitada, agachada | Um desenho inteiro, com respiração leve (feito) | A boca não mexe |

**Pose desenhada tem que obedecer ao peso.** Nossa primeira pose deitada era a cabeça em pé, só virada de lado. O cabelo não caía, não tinha sombra, o cobertor ficava reto, e parecia um adesivo (feito). Peça um desenho novo com peso, sombra e volume.

**Uma pose por vez.** Deixe um único lugar do código decidir a pose, e limpe a anterior em cada troca de cena. Uma revisão nossa achou cenas com ela sentada e em pé ao mesmo tempo (feito).

## Passo 6: exportar e pôr no app

1. Exporte na versão que o app sabe ler. Um arquivo novo demais nem abre num leitor antigo (lido).
2. **Anote tudo que foi mexido fora do Cubism**, como física e retoque na imagem final. A próxima exportação apaga esses ajustes em silêncio. Mantenha uma lista "refazer depois de exportar" e siga ela sempre (feito).
3. Em close, desenhe de novo em resolução maior. Esticar a imagem deixa o rosto borrado (feito).
4. O app escreve nos controles de entrada da física, e nunca nos de saída (lido).
5. Balão de fala fica fora do rosto. O nosso cobriu os olhos durante um aceno (feito).
6. Faça a conta do peso. Sem compressão, uma textura de 4096 ocupa uns 64 MB de memória de vídeo, e quatro passam de 250. Carregue a folha extra só quando a pose pedir (feito).
7. Teste num celular de verdade. Nós só testamos em tamanho simulado no computador, então não prometa mais do que isso.

## Passo 7: conferir no olho

**Teste sem erro não quer dizer bonito.** A pose de adesivo passou em todos os testes automáticos, e até na nossa primeira olhada. Só chame de pronto depois de olhar de perto.

Confira nesta ordem:

1. **Parada**, de corpo inteiro e em close.
2. **Extremos:** cabeça nos quatro cantos, olho fechado, boca aberta, e tudo isso junto.
3. **Meio do caminho:** pare o gesto na subida, no topo e na descida. O nosso cotovelo só ficava estranho com o braço levantado (feito).
4. **Cada roupa com cada gesto e cada pose.**
5. **Fundos:** claro, escuro e uma cor forte. A cor forte mostra os furos (lido).
6. **Dia e noite**, se o app muda a luz.
7. **Contato:** onde a mão encosta no objeto e o corpo encosta no móvel. Procure sombra, dobra e peso.
8. **Dentro do app**, e não só na prévia do editor.

Pra achar em que etapa quebrou, ponha lado a lado quatro imagens do mesmo instante: o desenho original, as camadas reunidas, o modelo parado e o primeiro quadro no app. O conserto é na primeira que ficou diferente (lido).

Pra mostrar uma mudança, faça antes e depois lado a lado, com os mesmos movimentos (feito).

**Outra IA como revisora ajuda, com duas condições:** ela só olha e lista, e você confere cada item na tela antes de mexer. De 91 itens numa revisão nossa, 88 eram reais (feito).

Ao entregar, diga também o que não deu pra conferir: som, celular real, alguma roupa.

## Passo 8: guardar e ter volta

1. **Trabalhe sempre numa cópia, uma mudança por vez.** O que está no app só muda depois do sim de quem aprova.
2. **Guarde três estágios:** o desenho em camadas (.psd), a montagem editável (.cmo3) e o pacote do app (.moc3, texturas, física e movimentos). O pacote sozinho não serve pra próxima manga.
3. **Antes de instalar**, copie a versão atual com data no nome e deixe pronto o caminho de volta.
4. **Teste a volta antes de precisar dela.** Uma cópia que nunca foi restaurada pode não funcionar (feito).
5. **Tenha uma cópia fora do computador** e confira se ela chegou inteira (feito).
6. **Pra apagar versão antiga**, liste exatamente o que sai e espere o sim.

## Erros que custaram tempo

Todos aconteceram com a gente.

1. **Estudar sem olhar a personagem.** De 49 estudos encomendados, uns 12 ajudaram. Primeiro grave ela, liste os defeitos e só então pesquise o que falta.
2. **Várias versões em paralelo.** Dois projetos do Cubism não se juntam fácil. Compare cedo, escolha uma base e siga só nela.
3. **Polir a parte errada.** Pergunte a quem aprova o que mais incomoda. No nosso caso era ela parada, e não o acabamento.
4. **Ler o pedido depressa.** A primeira pose deitada saiu com o rosto virado pro lado errado, e o pedido já dizia o lado certo. Repita com suas palavras o que vai desenhar antes de desenhar.
5. **Perguntar de um jeito vago.** Um "pode" no meio de três assuntos não diz o que foi aprovado. Pergunte uma coisa por vez e diga o nome dela.
6. **Controlar o editor pela tela.** Funciona, mas para quando alguém mexe no mouse ou abre uma janela. Prefira mexer em arquivo quando der, e salve com nome novo a cada bloco.
7. **Parar no meio sem anotar.** Uma aprovação já dada se perdeu numa parada, e foi preciso pedir de novo. Escreva num arquivo o que ficou pronto, o que foi aprovado, o que falta e como voltar.

## Licenças, conferidas em 28/12/2026

Confira de novo antes de lançar, porque mudam. Isto não é conselho jurídico.

- **Cubism Editor grátis:** uso comercial liberado pra pessoa física e empresa pequena, com vendas abaixo de 10 milhões de ienes por ano. O teste da versão paga serve só pra avaliar. ([comparação oficial](https://www.live2d.com/en/cubism/comparison/), [contrato do programa](https://www.live2d.com/eula/live2D-editor-software-license-agreement_en.html))
- **Publicar app com o SDK do Cubism:** pessoa física e empresa pequena não precisam de contrato nem de pagamento. A exceção é app que carrega modelos variados, tipo programa de VTuber, que passa por aprovação. ([licença do SDK](https://www.live2d.com/en/sdk/license/))
- **Gerador de imagem:** leia os termos do que você usar antes de publicar a arte.

## Créditos

O texto é próprio. Estes projetos ensinaram parte do método, e nenhum código ou arte deles está aqui:

- [ai-live2d-skill](https://github.com/W1ttyRat/ai-live2d-skill), de W1ttyRat, licença MIT: ordem da montagem, um braço por gesto, cuidados na exportação.
- [image-to-live2d](https://github.com/mvrks-inc/image-to-live2d), de mvrks-inc, licença Apache 2.0: achar em que etapa o desenho quebrou, e separar palma, objeto e dedos.
- [live2d-ai-vtuber-workflow](https://github.com/Fexas25/live2d-ai-vtuber-workflow), de Fexas25, textos em CC BY 4.0 e exemplos em MIT: medir no programa final, e não na prévia, e levar a sombra junto com a mecha. As ideias foram reescritas com outras palavras.
- [kinetic2d-skill](https://github.com/leozanee/kinetic2d-skill), de leozanee, licença MIT: uma mudança por pedido de imagem.
- [live2d-halfbody-skill](https://github.com/bellisji233/live2d-halfbody-skill), de bellisji233, licença MIT: fundo de cor forte pra achar furos.
- [image2live2d](https://github.com/Wzhang3912/image2live2d), de Wzhang3912, licença Apache 2.0, e [psd2live](https://github.com/tsunehimatoi/psd2live), de tsunehimatoi, licença GPL 3.0 com partes em MIT: programas citados como caminho.
- [Manual do Cubism](https://docs.live2d.com/en/cubism-editor-manual/top/), da Live2D Inc.: colagem, deformadores e física.

Live2D e Cubism são marcas da Live2D Inc. Este projeto não tem ligação com ela.
