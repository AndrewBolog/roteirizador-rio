# Estudo de rotas por CEP · Filial Rio

Cada rota é estudada a partir dos romaneios reais (SSW 0146). Para cada uma: faixas de CEP (5 dígitos), bairros, tamanho típico da carga e o que entrou no roteirizador.

## Escaninho 01 · Magé (QUV9F84, 3/4 FROTA)

**Base:** 10 romaneios entre 04/11 e 30/11, com 207 CTRCs, todos no QUV9F84. Um carro só por dia. Nenhum dia precisou de um segundo carro.

**Faixa de CEP:** 25900 a 25937, o município de Magé inteiro.

| CEP | Notas | Dias com entrega (de 10) | Bairros |
|---|---|---|---|
| 25900 | 41 | 10 | Centro, BNH, Santo Aleixo |
| 25901–25903 | 6 | 2 | Figueira, Vila Nova, Citrolândia, Mundo Novo |
| 25908 | 3 | 3 | Gandé, Jd Santo Antônio |
| 25911–25914 | 15 | 5 | Santo Aleixo: Poço Escuro, Vila Velha, Britador, Cascata, Jardim Gandé |
| 25915 | 10 | 7 | Piabetá, Centro |
| 25920–25922 | 9 | 4 | Santo Aleixo, Suruí, Campinho |
| 25925–25926 | 3 | 2 | Guia de Pacobaíba: São Lourenço, Jd da Paz |
| 25930 | 3 | 3 | Mauá: Maurimárcia, Praia da Esperança |
| 25931 | 86 | 10 | Piabetá / Vila Inhomirim |
| 25935–25937 | 16 | 6 | Fragoso, Pq Sayonara, Pq Caçula, Sampaio, Jd Nazareno, Pq Santana |

**Os dois pontos fixos da rota:** Centro de Magé (25900) e Piabetá/Inhomirim (25931). Os dois aparecem em todos os dias e somam 61% das notas.

**Tamanho da carga:**

| | Mínimo | Média | Máximo |
|---|---|---|---|
| NF | 5 | 19 | 30 |
| Entregas | 5 | 13 | 23 |
| Peso real | 1,2 t | 2,1 t | 3,2 t |

**Peso real x peso calculado:** em média, o peso calculado do SSW ficou 23% acima do peso real. No dia 17/11, por exemplo, foram 3.565 kg calculados para 2.010 kg reais.

**Exceção:** em 23/11, o carro levou 2 NF de Nova Iguaçu (R. Juiz Antônio Belot de Souza).

**No roteirizador:** CEP de 25900 a 25939 vai sempre para o escaninho 01, mesmo que o bairro ou a cidade venham escritos errados. O site já mandava todo Magé para o 01. No 455 de 11/12, as 55 notas com CEP de Magé caíram no 01.

**Fora da rota:** Guapimirim (CEP 25940 em diante) é atendido por outra filial e não entra no carro de Magé. Confirmado pelo Andrew em 11/12.

## Escaninho 02 · Guaratiba / Santa Cruz / Sepetiba (CXA4J27 IVECO + KVY7E89 Fiorino)

**Base:** 17 romaneios entre 04/11 e 30/11. Um deles (12/11) veio repetido. São 9 do KVY7E89 e 7 do CXA4J27, que só rodaram juntos em 3 dias (06/11, 09/11 e 30/11). Nos outros dias, um carro só fez a rota.

**Como a rota é dividida: por região e por peso.**

| | KVY7E89 (Fiorino) | CXA4J27 (IVECO) |
|---|---|---|
| Região principal | Guaratiba (CEP 23020–23036): Guaratiba, Pedra, Ilha e Barra de Guaratiba. Sepetiba (23530–23545). | Santa Cruz (23510–23595), Paciência (23573–23587), Cosmos e Inhoaíba (23060–23073) |
| Peso por nota | média de 24 kg, máximo de 265 kg | média de 90 kg, chega a 1.500 kg |
| Carga do dia | 160–450 kg reais, 7–17 entregas | 0,7–2,9 t reais, 7–16 entregas |

Nos três dias em que os dois carros rodaram, a Fiorino ficou com Guaratiba e Sepetiba, e o IVECO com Santa Cruz, Paciência e Cosmos. Uma nota leve de Santa Cruz às vezes entra na Fiorino para completar a carga.

**No roteirizador:**
- **Prioridade da Fiorino.** No escaninho 02, a KVY7E89 tem prioridade nos CEPs 23020–23039 (Guaratiba) e 23530–23549 (Sepetiba), desde que a nota tenha até 120 kg. O CXA4J27 fica com Santa Cruz, Paciência, Cosmos, Inhoaíba e todas as notas pesadas.
- **Ordem de enchimento.** A Fiorino enche primeiro com o 02. Só depois ela completa com outras rotas, como o 06.
- **Dia com pouca carga.** Se o 02 inteiro couber na Fiorino, ela faz a rota sozinha e o IVECO fica livre para reforçar outra rota.

## Escaninho 03 — Centro de Niterói (KTJ5180, 3/4)

Fonte: 18 romaneios do KTJ5180, de 03/11 a 30/11 (435 notas).

- **Área:** 95% das notas são do Centro de Niterói, com CEP 24020 (238 notas) e 24030 (174 notas). Às vezes ele também pega Ilha da Conceição (24050), o 24000 (Centro genérico) e a área de São Domingos e General Andrade Neves (24210).
- **Icaraí (24220/24230):** apareceu só 8 vezes em 435 notas, sempre nota pesada. O padrão é Icaraí ficar com os outros carros do 03.
- **Volume por dia:** de 9 a 34 notas, de 7 a 32 entregas e de 0,9 a 2,5 t de peso real. A média por nota é 64 kg e a mediana é 35 kg. 70 notas passaram de 120 kg.
- **Clientes que se repetem:** ASICS (entregas agendadas), Calçados Sonho, J.C.F. Balthazar, Pernambuco Motos, Elétrica Portugal e Impar.

**Regra no site:**
- O KTJ5180 só recebe notas com CEP de 24000 a 24039, que é o Centro propriamente dito. A regra vale também quando o bairro vem em branco ou escrito errado.
- Ajuste de 11/12: Ponta d'Areia (24040), Ilha da Conceição (24050) e Ingá/São Domingos (24210) saíram da faixa do KTJ. Nos romaneios, quem faz esses CEPs é a Fiorino ou o carro de Icaraí.
- Conferência com os romaneios: 418 das 435 notas do KTJ (96%) caem nessa faixa. As 17 de fora são 10 de Icaraí pesado e 7 notas soltas.
- Ele não pega nota de outra cidade, nem no repasse de notas atrasadas.
- O KWF5B05 (carro de Icaraí) não pega notas de 24000 a 24039. O LLY8H41 (Fiorino) pega o Centro só como sobra.

### Escaninho 03: Icaraí e o resto de Niterói (LLY8H41 Fiorino e HOA1G36 3/4)

Fonte: 20 romaneios, de 03/11 a 30/11. LLY8H41 tem 16 romaneios e 250 notas. HOA1G36 tem 6 romaneios e 116 notas.

**Fiorino LLY8H41**
- Sai quase todo dia.
- Faz Icaraí (124 notas), Fonseca (32), Santa Rosa (16), Barreto (13) e Ingá (8).
- Também faz 22 notas leves do Centro, quando o Centro sobra.
- São só notas leves: a maior tem 100 kg, a média é 15 kg e o total fica entre 140 e 410 kg por dia.
- Leva de 10 a 28 notas por dia.

**3/4 HOA1G36**
- Saiu só em 6 dias (04, 10, 11, 12, 13 e 30/11), sempre junto com a Fiorino.
- Faz sobretudo Icaraí (77 notas) e Ingá, com as notas pesadas. A média é 96 kg, a maior tem 1.093 kg e 27 notas passaram de 120 kg.
- Leva de 0,8 a 2,9 t por dia.
- O Ministério Público aparece 14 vezes.

**Leitura dos dados:**
- O Centro fica com o KTJ5180.
- A Fiorino desafoga Icaraí e os bairros em volta.
- Quando Icaraí tem carga pesada, entra um carro maior.

**Regra no site:**
- A Fiorino LLY8H41 não tem mais o bloqueio do Centro. As notas do Centro vão primeiro para o KTJ5180, e quando ele lota a Fiorino pega o que sobrar.
- Nota acima de 120 kg nunca vai para a Fiorino.

## Escaninho 04: Niterói Região Oceânica e Pendotiba (LIE6F12, 3/4)

Fonte: 15 romaneios do LIE6F12, de 04/11 a 30/11 (277 notas). Nesse período só esse carro fez a rota.

- **Bairros:** Itaipu (56 notas), Piratininga (45), São Francisco (29), Pendotiba (22), Serra Grande (18), Baldeador (11), Maravista (11), Charitas, Jurujuba, Badu, Camboinhas, Rio do Ouro e Engenho do Mato.
- **CEPs:**
  - 24310 a 24370 (240 notas)
  - 24140 e 24141, Baldeador e Caramujo (16 notas)
  - Pegou só 12 notas soltas do Centro e de Icaraí.
- **Volume por dia:** de 14 a 31 notas, de 13 a 31 entregas e de 0,7 a 2,4 t de peso real. A média por nota é 70 kg e 44 notas passaram de 120 kg.
- **O carro nunca saiu de Niterói.** Apareceu só uma nota fora, de São João de Meriti.

**Regras no site (11/12):**
- Os CEPs 24310 a 24379 e 24140 a 24141 vão para o 04, mesmo quando o bairro vem escrito errado (ITAUPU, PIRAPITINGA, em branco) ou mapeado para o 03 (Jacaré, Baldeador).
- Regra da ponte: carro de Niterói (03 e 04) só leva nota de Niterói, e carro do lado do Rio não leva nota de Niterói.

## Escaninho 05: Campo Grande (PVC3J98 3/4, mais KPW7B33 em novembro e HOA1G36 em dezembro)

Fonte: 28 romaneios.
- PVC3J98: 15 romaneios, 322 notas.
- KPW7B33 (KIA Bongo): 8 romaneios em novembro, 135 notas.
- HOA1G36: 5 romaneios de 03/12 a 09/12, 95 notas.

**Divisão confirmada: os dois primeiros números depois do "230" do CEP.**
- **PVC3J98 fica com 23010 a 23059.** As faixas mais fortes são 23045, 23050 e 23052, mais 23040/23042 e 23010 a 23017. Das notas dele com CEP 230xx, 314 de 319 (98%) estão nessa faixa.
- **O segundo carro fica com 23060 a 23099.** As faixas mais fortes são 23070 a 23097: 23080, 23085, 23087 e 23092.
  - Em novembro esse carro foi o KPW7B33: 127 de 132 notas (96%) na faixa.
  - Em dezembro passou a ser o HOA1G36: 91 de 93 notas (98%) na faixa.
- **Volume por dia:**
  - PVC3J98: de 13 a 35 notas e de 0,95 a 2,7 t.
  - KPW7B33: de 13 a 22 notas e de 0,6 a 1,3 t.
  - HOA1G36: de 11 a 25 notas e de 1,2 a 3,4 t.
- **Cuidado:** Cosmos, Inhoaíba e Paciência (rota 02) usam CEPs no meio dessas faixas (23058 a 23066 e 23073). Por isso o escaninho continua sendo definido pelo bairro, e a divisão por CEP vale só dentro do 05.

**Regra no site:** já estava certa.
- O PVC3J98 é "CEP<=59" e o HOA1G36 é "CEP>59". O site lê os dígitos 4 e 5 do CEP, o que equivale a 23059.
- Não foi preciso mudar nada.

## Escaninho 06: Bangu, Realengo e Sulacap (MTK7I78, 3/4)

Fonte: 18 romaneios do MTK7I78, de 03/11 a 30/11 (454 notas). Só esse carro fez a rota no período.

- **Bairros:** Bangu (218 notas), Realengo (60), Jardim Sulacap (59), Padre Miguel (49), Magalhães Bastos (17), Deodoro (10), Senador Camará (10), Campo dos Afonsos (6) e Vila Kennedy (4).
- **CEPs:**
  - 21810 a 21875: Bangu, Padre Miguel, Senador Camará e Vila Kennedy.
  - 21710 a 21775: Realengo, Sulacap e Campo dos Afonsos.
  - 21610 a 21616: Deodoro e Magalhães Bastos.
  - Juntas, essas faixas cobrem 98% das notas.
- **Volume por dia:** de 17 a 34 notas, de 17 a 31 entregas e de 0,7 a 2,6 t de peso real. A média por nota é 60 kg e 81 notas passaram de 120 kg.

**Regra no site (11/12):** os CEPs 21700 a 21879 vão para o 06, mesmo com bairro escrito errado ou em branco.
- Isso corrige Campo dos Afonsos, que a planilha mandava para o 21, mas que nos romaneios sempre sai no MTK7I78.
- Também corrige uma nota com CEP de Realengo e bairro "Benfica".
- Deodoro e Magalhães Bastos (2161x) continuam indo pelo bairro, porque Marechal Hermes (rota 24) usa os mesmos CEPs.

## Escaninho 07: Barra da Tijuca (GOS1E13 3/4 e LLN4E96 KIA Bongo)

Fonte: 35 romaneios, de 03/11 a 30/11. Veio um arquivo duplicado, que foi descartado.
- GOS1E13: 18 romaneios, 526 notas.
- LLN4E96: 17 romaneios, 379 notas.
- Os dois saem juntos quase todo dia.

**Divisão por CEP:**
- **GOS1E13 (3/4)** faz o começo da Barra e o Itanhangá: 22611 a 22641, que inclui Jardim Oceânico, Armando Lombardi e Tijucamar (22631 tem 165 notas). Faz também a maior parte do 22640, o CEP genérico da Av. das Américas (211 notas).
  - Por dia: de 22 a 39 notas e de 0,65 a 3,0 t.
  - Média de 46 kg por nota; 43 notas passaram de 120 kg.
- **LLN4E96 (KIA Bongo)** faz a Barra do meio para o fim: 22775 e 22776 (102 notas) e 22790 a 22793 (170 notas). No 22640 entra como apoio (92 notas, a maioria no BarraShopping, Av. das Américas 4666).
  - Por dia: de 16 a 31 notas e de 0,2 a 1,5 t.
  - Média de 35 kg por nota; a maior nota teve 351 kg.

**Regra no site (11/12):** LLN4E96 = "07@22770-22799+22640".
- O KIA tem prioridade nas notas do 07 com CEP de 22770 a 22799.
- O 22640 ele só pega se sobrar espaço.
- Do 22611 ao 22641 e o Itanhangá ficam com o GOS1E13.
- O formato "+" foi criado agora: a faixa antes do "+" tem prioridade, e a faixa depois do "+" só é permitida.

## Escaninho 08: Recreio (KMY5448)

Fonte: 20 romaneios do KMY5448, de 03/11 a 30/11 (435 notas). Só esse carro fez a rota no período; em 12/11 ele saiu duas vezes.

- **CEPs:** 22790 (327 notas) e 22795 (57) cobrem 88% das notas. Também aparecem 22640 (28 notas, Av. das Américas) e 22783 (6).
- **Bairros:** Recreio dos Bandeirantes, escrito de muitas formas (REC BANDEIRANTES, RECREIO DOS BANDEIR e outras), mais 35 notas com bairro "Barra da Tijuca".
- **Volume por dia:** de 7 a 31 notas e de 0,2 a 1,9 t de peso real. A média por nota é 45 kg e 42 notas passaram de 120 kg.

**Regras no site (11/12):**
- Os CEPs 22790 a 22792 e 22795 a 22799 vão para o 08, mesmo com bairro errado. Isso corrigiu 5 notas no 455 de 10/12: Recreio que caía no 07, no 09 e no 16.
- O 22793 continua sendo do 07: nos romaneios, o LLN4E96 fez esse CEP 168 vezes.
- A prioridade do LLN4E96 passou a ser 22770 a 22794, para não pegar o 22795 do Recreio.

## Escaninhos 09, 10 e 11: Jacarepaguá (LAF5468, LPZ9F54, LJI9745, KWK7I47)

Fonte: 60 romaneios, de 03/11 a 30/11.
- LAF5468: 18 romaneios, 403 notas.
- LJI9745: 17 romaneios, 272 notas.
- LPZ9F54: 14 romaneios, 179 notas.
- KWK7I47: 11 romaneios, 164 notas.

**Os 4 carros trabalham em duas duplas por região, não por escaninho.** Em cada dupla, um 3/4 leva as notas pesadas e uma Fiorino leva as leves.
- **Freguesia, Anil, Pechincha, Gardênia, Cidade de Deus e Itanhangá: CEP 22740 a 22779**
  - LAF5468 (3/4): média de 67 kg por nota, de 14 a 34 notas e de 1,0 a 2,3 t por dia.
  - LPZ9F54 (Fiorino): média de 11 kg por nota, maior nota de 61 kg, até 227 kg por dia.
- **Taquara, Tanque, Curicica, Vargem Pequena, Vargem Grande e Camorim: CEP 22710 a 22739 e 22780 a 22789**
  - LJI9745 (3/4): média de 103 kg por nota, com notas de até 3,5 t e até 5,4 t por dia.
  - KWK7I47 (Fiorino): média de 13 kg por nota, maior nota de 67 kg, até 280 kg por dia.
- O 22775 (Jacarepaguá genérico e Barra Olímpica) aparece nas duas duplas, mas a maior parte foi com LAF e LPZ (157 contra 70).

**Diferença em relação à planilha ROTAS:**
- A planilha põe Freguesia no 09 (o escaninho de LJI e KWK) e Curicica e Vargens no 11 (o escaninho de LAF e LPZ).
- Na prática é o contrário: a Freguesia sai com LAF e LPZ, e Curicica e Vargens saem com LJI e KWK.

**Regra no site (11/12):**
- Os 4 carros ficam fixos em 09, 10 e 11.
- LAF5468 e LPZ9F54 fazem só o CEP 22740 a 22779, e têm prioridade nessa faixa.
- LJI9745 e KWK7I47 fazem o resto dos três escaninhos.
- Nota acima de 120 kg nunca vai para Fiorino.

## Escaninho 12: São Cristóvão, Benfica, Vasco e Caju (KYN0I16)

Fonte: 18 romaneios do KYN0I16, de 03/11 a 30/11 (341 notas). Só esse carro fez a rota no período.

- **CEPs:** 20910 a 20941, com 319 notas (93%). Os mais fortes são 20941 (73 notas), 20930 (52), 20921 (48), 20910 (46) e 20940 (46).
- **Bairros:** São Cristóvão (226), Benfica (69), Vasco da Gama (18) e Praça da Bandeira (4).
- **Volume por dia:** de 12 a 26 notas e de 0,5 a 1,9 t de peso real. A média por nota é 69 kg e 57 notas passaram de 120 kg.
- A placa certa é KYN0I16. O "KYN0I6" que aparecia nos apontamentos era erro de digitação.

**Regra no site (11/12):** os CEPs 20910 a 20941 vão para o 12. No 455 de 10/12, isso corrigiu notas de São Cristóvão que o setor do SSW mandava para o 26.

## Escaninhos 13 e 14: Méier (KXB6F75) e Del Castilho/Cachambi (KFW3947)

Fonte: 41 romaneios, de 03/11 a 30/11.
- KXB6F75: 19 romaneios, 433 notas.
- KFW3947: 19 romaneios, 539 notas.
- TDT6D47: 2 romaneios, 24 notas.
- LQM9J38: 1 romaneio, 13 notas.

**KXB6F75 (3/4, escaninho 13)**
- Bairros: Méier (162 notas), Engenho de Dentro, Engenho Novo, Riachuelo, Jacaré, São Francisco Xavier, Lins, Rocha e Sampaio.
- CEPs: 20710 a 20735 (178 notas) e 20950 a 20975 (112 notas). Também faz um pouco de 20770 a 20785.
- Por dia: de 12 a 33 notas e de 0,8 a 2,5 t. Média de 77 kg por nota.

**KFW3947 (3/4, escaninho 14)**
- Bairros: Del Castilho (181 notas), Cachambi (93), Pilares, Higienópolis, Inhaúma, Piedade, Quintino, Todos os Santos e Tomás Coelho.
- CEPs: 20740 a 20771 (com 20760, 20765 e 20771 como os mais fortes) e 21050 a 21061 (89 notas).
- Por dia: de 6 a 59 notas e de 0,4 a 2,8 t. Média de 65 kg por nota.

**As Fiorinos TDT6D47 e LQM9J38** entraram só 3 vezes, com notas leves (máximo de 56 kg), para desafogar os dois 3/4.

**Regras no site (11/12):** a tabela de bairros já batia em 85% a 90% das notas. Entraram faixas de CEP só onde os dados não deixam dúvida:
- 20710 a 20730 e 20950 a 20979 vão para o 13.
- 20760 a 20766 e 21050 a 21061 vão para o 14.
- Isso corrigiu as notas do Jacarezinho (21050), que o SSW espalhava por 09, 21, 22, 23, 25 e 26.
- A faixa de 20735 a 20785 é dividida entre os dois carros, então continua indo pelo bairro.

**Fiorinos de apoio no 13 e no 14 (11/12, ajustado conforme o Andrew)**
- A TDT6D47 e a LQM9J38 não são fixas no 13 e no 14. Elas entram só para desafogar quando a rota estoura.
- **Regra no site:**
  - As duas ficam livres. Quando sobra nota leve do 13 ou do 14, a Fiorina escolhida é uma delas, antes das outras.
  - Se o 13 e o 14 não estouram, elas ficam disponíveis para qualquer outra rota.
  - A TDT6D47 continua fixa no 19 e no 20, porque foi o que ela fez nos apontamentos de 10/12.

## Escaninho 15: Tijuca (LSL1C93 3/4 e MTC1H85 KIA Bongo)

Fonte: 24 romaneios, de 03/11 a 30/11.
- LSL1C93: 13 romaneios, de 03/11 a 19/11, 417 notas.
- MTC1H85: 11 romaneios, 215 notas.
- Os dois saíram juntos em 8 dias.

**LSL1C93 (3/4, notas pesadas)**
- Bairros: Tijuca baixa, Rio Comprido, Maracanã, Catumbi, Praça da Bandeira e Estácio.
- CEPs: 20250 a 20271 (183 notas) e 20511/20520 (142 notas).
- Por dia: de 24 a 46 notas e de 1,1 a 2,9 t. Média de 64 kg por nota.

**MTC1H85 (KIA Bongo, notas leves)**
- Bairros: Andaraí, Vila Isabel, Grajaú e Tijuca alta.
- CEPs: 20530 a 20561 (107 notas). Quando sobra espaço, também faz parte do 2052x e entrou em Botafogo algumas vezes para ajudar.
- Por dia: de 11 a 26 notas e de 0,5 a 1,05 t. Média de 37 kg por nota.

**Regra no site (11/12, corrigida conforme o Andrew):**
- O LSL1C93 é o carro fixo da rota e sai sempre. Ele faz o 15 inteiro.
- O MTC1H85 é apoio: só recebe nota do 15 depois que o LSL1C93 lota, e não tem prioridade por CEP.
- A divisão por região que aparece nos romaneios é só reflexo de como a sobra foi separada nos dias em que o 15 lotou.

## Escaninho 16: Copacabana e Leme (KPY5E93, IVECO baú)

Fonte: 19 romaneios do KPY5E93, de 03/11 a 30/11 (488 notas). Só esse carro fez a rota no período.

- **CEPs:** 22010 a 22081, com 438 notas (90%). Também aparecem 28 notas de Ipanema (22410 a 22421).
- **Bairros:** Copacabana (404 notas), Leme (14) e Ipanema (28).
- **Volume por dia:** de 3 a 39 notas, até 37 entregas e de 0,6 a 2,1 t de peso real. A média por nota é 45 kg e 40 notas passaram de 120 kg.
- O cadastro do IVECO tem 1.900 kg. Em pelo menos um dia o carro levou 2,1 t reais.

**Regra no site (11/12):** os CEPs 22010 a 22089 vão para o 16, mesmo com bairro errado. As notas de Ipanema continuam indo pelo bairro para o 17. Quando o 17 estoura, a sobra pode ir para o KPY5E93.

## Escaninhos 17 e 18: Ipanema, Leblon, Gávea e São Conrado (LLY9J41, IVECO baú)

Fonte: 16 romaneios do LLY9J41, de 03/11 a 30/11 (540 notas). Um só carro faz os dois escaninhos.

- **Bairros:** Leblon (199 notas), Ipanema (166), Gávea (61), São Conrado (40), Jardim Botânico (34), Lagoa (14), Vidigal e Rocinha.
- **CEPs:**
  - 22410 a 22441: Ipanema, Leblon e Lagoa (360 notas).
  - 22450 a 22471: Gávea e Jardim Botânico (131 notas).
  - 22610: São Conrado (38 notas).
- **Volume por dia:** de 19 a 45 notas, até 42 entregas e de 0,7 a 1,4 t de peso real. São notas leves: média de 31 kg, e a maior teve 280 kg.

**Regra no site (11/12):**
- O LLY9J41 continua fixo no 17 e no 18.
- Os CEPs 22410 a 22441 vão para o 17, e os CEPs 22450 a 22479 e 22610 vão para o 18. Isso cobre as notas com bairro em branco.
- O LSX1880 (3/4 rampa) é o primeiro carro chamado quando sobra nota, como já estava pelo aprendizado de 10/12.

## Escaninhos 19 e 20: Botafogo, Flamengo, Catete e Laranjeiras (KPW0I85, carro de produção)

Fonte: 13 romaneios do KPW0I85, de 09/11 a 30/11 (437 notas). Um só carro faz os dois escaninhos.

- **Bairros:** Botafogo (250 notas), Catete (48), Flamengo (43), Laranjeiras (24), Humaitá (12), Glória (12), Cosme Velho (8) e Urca (8).
- **CEPs:**
  - 22210 a 22245: Catete, Glória, Flamengo, Laranjeiras e Cosme Velho.
  - 22250 a 22291: Botafogo, Humaitá e Urca.
  - Juntas, essas faixas cobrem 98% das notas.
- **Volume por dia:** de 23 a 43 notas, até 41 entregas e de 0,6 a 1,5 t de peso real. A média por nota é 34 kg; 25 notas passaram de 120 kg e a maior teve 480 kg.

**Regras no site (11/12):**
- O KPW0I85 continua fixo no 19 e no 20, como carro de produção. Ele pode passar de 35 notas, e nota acima de 250 kg ou 1,5 m³ vai para carro maior.
- Os CEPs 22210 a 22249 vão para o 20, e os CEPs 22250 a 22299 vão para o 19. Isso cobre as notas com bairro em branco.
- A capacidade do KPY5E93 (Copacabana) fica em 1.900 kg, confirmado pelo Andrew.

## Escaninhos 21 e 24: Madureira e subúrbio (LLE1E30 e KYJ3C92, os dois 3/4)

Fonte: 38 romaneios, de 03/11 a 30/11. Os dois carros saíram juntos nos 19 dias.
- LLE1E30: 541 notas.
- KYJ3C92: 325 notas.

**LLE1E30 (carga fracionada)**
- Bairros: Madureira (221 notas), Cascadura (64), Vila Valqueire (38), Irajá (38), Rocha Miranda (30), Bento Ribeiro (29), Praça Seca (20), Colégio (20), Marechal Hermes e Oswaldo Cruz.
- CEPs: 21310 a 21381, mais 21230 a 21235 e 21510 a 21555.
- Por dia: de 16 a 47 notas, até 40 entregas e de 0,9 a 2,9 t.
- Média de 74 kg por nota; 36 notas passaram de 250 kg (7%), e a maior teve 743 kg.

**KYJ3C92 (carga pesada)**
- Bairros: Madureira (133 notas, quase todas no 21360), Turiaçu (58), Guadalupe (46), Coelho Neto (32), Irajá e Barros Filho.
- CEPs: 21360, 21530 a 21545 e 21660 a 21675.
- Por dia: de 4 a 34 notas e de 1,3 a 3,5 t.
- Média de 142 kg por nota; 106 notas passaram de 120 kg, e a maior teve 3,2 t.

**Leitura dos dados:** a divisão principal é por peso, como o Andrew já tinha passado: fracionado no LLE e pesado no KYJ. Há também uma tendência de região: o KYJ fica mais com Turiaçu, Guadalupe e Coelho Neto, e o LLE com Cascadura, Valqueire e Praça Seca.

**Teste de 11/12:** testei dar ao KYJ prioridade de CEP em Turiaçu, Guadalupe e Coelho Neto. Não mudou o resultado, porque ele lota de peso antes. Por isso a regra ficou como estava.
- **Ajuste de 11/12 (confirmado pelo Andrew):** o LLE1E30 pode levar nota acima de 250 kg, como nos romaneios. A nota pesada vai primeiro para o KYJ3C92, e o LLE só pega quando o KYJ lota.

## Escaninhos 22 e 23: Centro do Rio (BWH7F13 e JFQ4808, os dois 3/4)

Fonte: 38 romaneios, de 03/11 a 30/11.
- BWH7F13: 18 romaneios, 583 notas.
- JFQ4808: 20 romaneios, 473 notas.

**BWH7F13: Saara, Central e Lapa**
- CEPs: o 20061 sozinho tem 205 notas. Somando 20040 a 20071, são 462 notas. Também faz 20230/20231 e 20211.
- Por dia: de 21 a 44 notas, até 40 entregas e de 0,7 a 2,9 t. Média de 63 kg por nota.

**JFQ4808: Castelo, Cinelândia e zona portuária**
- Castelo e Cinelândia: CEPs 20010 a 20031 (139 notas).
- Saúde, Santo Cristo e Gamboa: CEPs 20080 a 20091 (97 notas).
- Santo Cristo e Cidade Nova: CEPs 20220/20221 (65 notas).
- Por dia: de 13 a 32 notas e de 1,3 a 3,0 t. As notas são mais pesadas: média de 87 kg, com 93 notas acima de 120 kg.

O 20040 é dividido entre os dois carros.

**Regra no site (11/12):** para as notas do 22 (Centro):
- O BWH7F13 tem prioridade no CEP 20040 a 20079.
- O JFQ4808 tem prioridade nos CEPs 20000 a 20039, 20080 a 20099 e 20200 a 20259.
- Quando um carro lota, o outro pega o resto.
- As notas do 23 (Saúde, Santo Cristo, Gamboa e Cidade Nova) continuam sendo divididas entre os dois.

No 455 de 10/12, o BWH ficou com o Saara e o JFQ com o Castelo e a zona portuária. Como os dois lotam de peso, ainda sobra um pouco de mistura.

## Escaninho 25: Leopoldina e Ilha do Governador (KVK7I33 e KNV2351, os dois 3/4)

Fonte: 31 romaneios, de 03/11 a 30/11.
- KVK7I33: 19 romaneios, 388 notas.
- KNV2351: 12 romaneios, 251 notas.

**KVK7I33: Bonsucesso, Olaria e Ramos**
- CEPs: 21020 a 21042 (360 notas) e 21060.
- Por dia: de 11 a 30 notas e de 0,7 a 2,3 t. Média de 72 kg por nota.

**KNV2351: Ilha do Governador**
- Bairros: Jardim Guanabara, Jardim Carioca, Galeão, Cidade Universitária, Portuguesa, Tauá, Cacuia, Cocota e Bancários.
- CEPs: 21910 a 21942 (180 notas).
- Também faz Ramos (21031) quando sobra espaço.
- Por dia: de 15 a 30 notas e de 0,7 a 2,7 t. Média de 76 kg por nota.

**Regras no site (11/12):**
- Prioridade dentro do 25: o KNV2351 fica com a Ilha (21900 a 21999), e o KVK7I33 com Bonsucesso, Olaria e Ramos (21000 a 21079). Quando um lota, o outro pega a sobra.
- Faixas de CEP:
  - 21020 a 21042, 21060 e 21900 a 21999 vão para o 25.
  - A faixa do 14 foi ajustada para 21050/21051 e 21061, porque o 21060 é Bonsucesso/Manguinhos e fica com o KVK.
- No 455 de 10/12, o KVK deixou de pegar notas de 9 escaninhos diferentes e ficou só no 25.

### Escaninho 25: áreas de comunidade (Maré, Manguinhos, Alemão)

Fonte: 5 romaneios do KWF5B05 (KIA Bongo), de 04/11 a 26/11 (74 notas).
- Locais: Maré (CEPs 21042 a 21046: Nova Holanda, Teixeira Ribeiro, Dezessete de Fevereiro, Via A e Via B), Manguinhos, Bonsucesso dentro da comunidade, Caju, Mangueira e Jacarezinho.
- Ele também pegou notas da Ilha do Governador.

**Regra do Andrew:** o KVK7I33 e o KNV2351 não entram em comunidade. Essas notas vão para Fiorino ou KIA Bongo.

**Regra no site (11/12):**
- Nota do 25 com CEP de 21042 a 21046, ou com bairro Maré, Manguinhos, Alemão, Nova Holanda, Parque União, Baixa do Sapateiro, Vila do João, Vila do Pinheiro, Timbau, Nova Maré ou Rubens Vaz, só vai para Fiorino ou KIA.
- O KZE2G72 (KIA) é o primeiro chamado para essas notas.
- O KWF5B05 é carro de Niterói, então a regra da ponte impede que ele seja usado aqui.
- No 455 de 10/12, as 5 notas de comunidade foram todas para o KZE2G72.
- **Ajuste de 11/12 (confirmado pelo Andrew):**
  - O KWF5B05 continua em Icaraí.
  - A comunidade do 25 vai primeiro para uma Fiorino livre, que junta as notas de comunidade do dia.
  - O KZE2G72 (KIA) só entra para as notas que não cabem em Fiorino: acima de 120 kg, ou quando a Fiorino lota.
  - No 455 de 10/12, a Fiorino KPG6G23 levou as 2 notas leves, e o KZE2G72 as 3 pesadas (254 a 325 kg).

### Escaninho 26: Penha, Penha Circular, Cordovil, Vila da Penha

Fonte: 38 romaneios de 03/11 a 30/11 (33 do 26 e 5 do KWF5B05, que são da comunidade do 25).

**KZW3H11 (Iveco Baú 1,9 t, "Penha - Produção"):** 19 romaneios, 462 notas.
- De 17 a 35 notas por dia, média de 1 t. Média de 41 kg por nota.
- Só 6 notas passaram de 250 kg, e a maior teve 272 kg.
- Bairros: Penha, Penha Circular, Vila da Penha, Vicente de Carvalho, Jardim América, Vigário Geral, Cordovil, Parada de Lucas, Vila Kosmos, Vista Alegre e Brás de Pina.

**AMV6C42 (3/4, 3,5 t):** 14 romaneios, 213 notas.
- De 7 a 27 notas por dia, média de 3 t. Faz as notas pesadas (36 notas acima de 250 kg) e os clientes grandes: ABRASEG, ODAPEL e DE MILLUS.
- Mesma região do KZW, mais concentrado em Penha Circular e Cordovil (21010 a 21020).

**Como dividem:** os dois rodam a mesma região. A divisão é pelo peso da nota, não pelo CEP. O KZW faz a produção (muitas entregas leves) e o AMV fica com as pesadas.

**CEPs do 26:** 21010 a 21020, 21070/21071, 21210 a 21229 e 21240 a 21259.
- 21021 (Olaria) continua no 25, porque nos romaneios do KVK7I33 aparece 96 vezes.
- 21230 a 21239 (Vicente de Carvalho e Irajá) ficou sem faixa, porque o LLE1E30 do 21/24 também roda lá. Quem decide é o bairro.

**Regras no site (11/12):**
- Faixas de CEP: 21020 passou do 25 para o 26 (eram 214 notas do 26 contra 5 do 25). O 25 agora começa em 21021.
- A prioridade do KVK7I33 ficou em 21021 a 21069 e 21072 a 21079.
- O KZW3H11 virou carro de produção: até 250 kg e 1,5 m³ por nota, até 60 entregas. Nota acima disso vai para o AMV6C42.
- Ajuste geral: carro de produção agora é o primeiro chamado para nota leve dentro do escaninho dele. Isso também vale para o KPW0I85 (19/20) e o LLE1E30 (21/24). Assim o 3/4 guarda espaço para as notas pesadas.
- No 455 de 10/12:
  - Antes, o KZW nem saía e o AMV levava 22 notas, quase todas leves.
  - Agora o KZW leva 26 notas (1,8 t) e o AMV 5 notas pesadas (3,2 t).
- No 455 antigo:
  - O KZW deixou de rodar notas de 10 escaninhos e ficou só no 26, com 40 notas.
  - O AMV ficou com as pesadas.
  - Notas forçadas caíram de 47 para 45, e os pedidos de carro extra de 7 para 5.

### Escaninho 27: Queimados

Fonte: 11 romaneios do KPC9A26 (3/4, 3,5 t), de 04/11 a 30/11 (112 notas).
- Cidades:
  - Queimados: 64 notas, 13,7 t. Distrito Industrial (CEP 26373, 41 notas), Jardim Excelsior, Jardim Riachão e Centro.
  - Nova Iguaçu: 41 notas, 7 t. Todas do escaninho 32: Miguel Couto, Austin, Jardim Tropical, Vila Guimarães, Cerâmica, Corumbá, Da Viga, Posse e Cachoeiras.
- Por dia: de 6 a 18 notas e de 1,3 a 2,7 t. Carro de nota pesada: 26 das 112 notas passam de 250 kg.
- Queimados vem primeiro. Quando o dia de Queimados é fraco (17/11 e 06/11), ele completa com Nova Iguaçu.
- Não apareceu nenhum romaneio da Fiorino LRC4G26 neste lote.

**Regras no site (11/12):**
- O KPC9A26 é o carro do 27 e faz o 32 como apoio. Ele só entra no 32 depois do LTD0413 e da EUX4596.
- A faixa de CEP 26300 a 26399 (Queimados e Japeri) vai para o 27.
- No 455 antigo:
  - O KPC deixou de rodar notas de 7 escaninhos e ficou só no 27 e no 32.
  - A Fiorino LRC4G26 saiu no 27.
  - Notas forçadas: de 45 para 43.
  - Pedidos de carro extra: de 5 para 6. O novo é uma nota do 29, que antes ia no KPC.
- No 455 de 10/12 nada mudou: o KPC levou só o 27, com 6 notas e 2,6 t.

### Escaninho 28: São João de Meriti e Pavuna

Fonte: 6 romaneios. São 5 do LQA4I43 (3/4), de 08/12 a 11/12, com 70 notas, e 1 do LCM7B99 (Iveco Baú 1,9 t), de 30/11, com 18 notas.
- **LQA4I43:**
  - Atende quase só São João de Meriti: Centro, Vilar dos Teles, Venda Velha, Coelho da Rocha, Jardim Meriti, Éden e Agostinho Porto (CEPs 25510 a 25586).
  - Faz também a Pavuna do Rio (21515 a 21535 e 21650).
  - Por dia: de 9 a 22 notas e de 0,7 a 1,6 t. 14 notas passaram de 120 kg, e a maior teve 502 kg.
- **LCM7B99:** rodou a mesma região do LQA (Vilar dos Teles, Tomazinho, Parque Tietê e Venda Velha), com 18 notas e 1,5 t. Não estava fixo em nenhum escaninho.
- Não apareceu romaneio da Fiorino PUC1C85, que já estava fixa no 28.

**Regras no site (11/12):**
- O LQA4I43 continua como o carro do 28.
- O LCM7B99 ficou fixo no 28 como apoio: entra quando o LQA lota.
- A faixa de CEP 25500 a 25599 (São João de Meriti) vai para o 28.
- A Pavuna continua pelo bairro, porque a faixa 215xx é do 21/24 (Coelho Neto e Irajá).
- No 455 antigo:
  - O LCM deixou de rodar no 16/18 e ficou no 28.
  - Notas forçadas: de 43 para 32.
  - Notas que ficaram fora: de 134 para 125.
- No 455 de 10/12, o LCM levou 1 nota de 1,5 t que sobrou do 28.
- **Ajuste de 11/12 (decisão do Andrew):** no 28 fica só o LQA4I43. O LCM7B99 saiu do 28 e voltou a ser carro livre. A faixa de CEP de São João de Meriti continua.

### Escaninho 29: Belford Roxo, Nilópolis e Mesquita

Fonte: 9 romaneios do BWE7D70 (3/4), de 01/12 a 11/12 (163 notas).
- Cidades:
  - Belford Roxo: 66 notas, CEPs 26110 a 26187.
  - Nilópolis: 48 notas, sendo 36 no Centro.
  - Mesquita: 31 notas, CEPs 26500 a 26587.
  - Rio: 17 notas, na Pavuna (21520 a 21535) e em Anchieta/Parque Anchieta (21625 a 21645).
- Por dia: de 14 a 25 notas e de 0,9 a 2,5 t. 15 notas passaram de 250 kg, e a maior teve 685 kg.
- Ele é o único carro da rota e roda as três cidades todo dia.

**Regras no site (11/12):**
- Faixas de CEP que vão para o 29: 26100 a 26199 (Belford Roxo), 26500 a 26599 (Nilópolis e Mesquita) e 21620 a 21649 (Anchieta e Parque Anchieta).
- A Pavuna continua pelo bairro, porque o LQA4I43 do 28 também roda lá.
- No 455 de 10/12 nada mudou.
- No 455 antigo:
  - Uma nota a mais caiu no 29 pelo CEP.
  - Como o BWE já estava lotado nesse dia, ela virou pedido de carro extra (de 6 para 7).

### Escaninho 30: Duque de Caxias (1º distrito)

Fonte: 37 romaneios, de 03/11 a 30/11: 18 do GVI2I22 (302 notas) e 19 do KYT1865 (452 notas). Os dois são 3/4.
- **KYT1865 (Centro):**
  - Centro de Duque de Caxias: CEPs 25010 a 25029, com 213 notas no bairro Centro.
  - Jardim 25 de Agosto: 25070 a 25079.
  - Também Vila Flávia, Parque Lafaiete e Engenho do Porto.
  - Por dia: de 13 a 39 notas e de 0,6 a 3 t.
- **GVI2I22 (lado de Gramacho):**
  - Jardim Gramacho, Vila São Luís e Vila São Sebastião: 25050 a 25069.
  - Olavo Bilac e Jardim Leal: 25030 a 25036. Vila Rosário, Sarapuí e Parque Alvorada: 25040 a 25050.
  - Vila São Luís: 25086.
  - Algumas notas de Chácaras Arcampo (25260).
  - Por dia: de 9 a 25 notas e de 0,7 a 2,7 t.
  - Levou 14 notas de um cliente em Ramos (21031, Comercial Elétrica), que fica fora da região.
- **Dividem:** o Parque Duque (25085), com 63 notas do GVI e 57 do KYT.

**Regras no site (11/12):**
- A faixa de CEP 25000 a 25099 vai para o 30. Isso corrige notas de Duque sem bairro, que caíam no 31.
- Prioridade dentro do 30:
  - KYT1865: 25010 a 25029 e 25070 a 25079.
  - GVI2I22: 25000 a 25009, 25030 a 25069 e 25080 a 25099, menos o 25085.
  - O 25085 fica livre para os dois.
  - Quando um carro lota, o outro pega a sobra.
- No 455 antigo:
  - Notas forçadas: de 43 para 41.
  - Pedidos de carro extra: de 7 para 5.
- No 455 de 10/12, a troca foi pequena: o KYT ficou com o 25025, e o GVI com o Parque Duque.
- **Ajuste de 11/12 (Andrew): a Fiorino PUC1C85 não é fixa no 28.** Ela só entra quando a rota lota, o que quase nunca acontece. Agora ela é livre e tem preferência no 28, igual às Fiorinos do 13/14.
- **Ajuste do 30 (Andrew): a Comercial Elétrica PJ (Ramos) vai sempre no GVI2I22.** Regra de cliente: a nota vai para o escaninho 30 e só o GVI pode levá-la.
  - No 455 de 10/12, as notas liberadas dela foram para o GVI.

### Escaninho 31: Duque de Caxias (2º, 3º e 4º distritos)

Fonte: 55 romaneios, de 03/11 a 30/11. Os três carros saem juntos quase todo dia.
- **JJZ1F13 (Truck):** 18 romaneios, 152 notas.
  - Média de 8 notas e 2 t por dia. 31 notas passaram de 250 kg, e a maior teve 3,2 t.
  - 114 das 152 notas são do CEP 25230 (Pilar e Chácaras Rio-Petrópolis): ASICS, BMB, Castro e Sargento Ferragens.
  - Também levou notas pesadas em Ramos e Penha: Guanabara Diesel, Miriam Minas Rio e Accioly.
- **KVI6930 (3/4):** 18 romaneios, 155 notas, média de 9 notas e 1,2 t por dia. Roda todo o 31: Jardim Primavera, Pilar, Xerém, Vila Santa Cruz, Santa Cruz da Serra, Saracuruna, Capivari e Mantiquira (CEPs 25210 a 25279).
- **LQT6B22 (Fiorino):** 19 romaneios, 151 notas, média de 8 notas e 200 kg por dia. Só nota leve (a maior teve 195 kg), em Xerém, Jardim Primavera, Campos Elíseos e Vila Actura.
- Não apareceu romaneio do LNC9355, que é apoio do 31.

**Regras no site (11/12):**
- A faixa de CEP 25200 a 25299 vai para o 31.
- O JJZ1F13 tem prioridade no 25230 (Pilar e Chácaras Rio-Petrópolis). Por ser truck, continua pegando só nota volumosa, até 6 paradas.
- A LQT6B22 virou Fiorino de produção do 31: é a primeira chamada para nota leve (até 120 kg). Antes ela ficava parada e o KVI levava tudo.
- No 455 de 10/12, a LQT saiu com 9 notas (292 kg).
- No 455 antigo, a LQT saiu com 13 notas (500 kg). Notas forçadas: 41, contra 49 depois do ajuste da PUC. Pedidos de carro extra: 8.
- **Ajuste do JJZ1F13 (Andrew, 11/12):** o JJZ leva as notas de agendamento do alto de Caxias e tem uma coleta importante lá. Por isso não pode sair cheio.
  - Nos romaneios ele saiu com 0,3 a 4,2 t, média de 2 t.
  - O site agora limita o JJZ a 6 t (metade do truck) e 12 entregas. O resto do baú fica livre para a coleta.
  - Ele só pega nota do 31. Não recebe sobra de outras rotas.
  - Nota agendada do 31 vai primeiro para o JJZ, mesmo nota leve. Isso é uma exceção à regra do truck, que só leva nota volumosa.
  - No 455 de 10/12, as 4 agendadas do 31 foram todas no JJZ (5,4 t).
  - No 455 antigo (dia pesado no 31, com agendadas de 1,2 a 1,8 t), o JJZ fechou em 5,9 t. Duas agendadas pesadas foram para o KVI, que deixou de ajudar outras rotas, e as notas forçadas subiram de 41 para 59.

### Escaninhos 32 e 33: Nova Iguaçu

Fonte: 30 romaneios, de 03/11 a 30/11. São 19 do LTD0413 (3/4, 501 notas) e 11 da Fiorino EUX4596 (109 notas).
- **LTD0413:** sai todo dia, com média de 26 notas e 1,9 t.
  - O forte é o centro de Nova Iguaçu: CEPs 26210 a 26299, com Centro (263 notas), Da Luz, Juscelino, Jardim Império, Comendador Soares, Riachão, Cabuçu e Santa Eugênia.
  - Também fez Mesquita (26550), com 13 notas.
  - 27 notas passaram de 250 kg.
- **EUX4596 (Fiorino):** saiu em 11 dos 19 dias, com média de 10 notas e 219 kg. A maior nota teve 150 kg.
  - Faz o norte de Nova Iguaçu (CEPs 26010 a 26089): Miguel Couto, Posse, Austin, Cerâmica, Vila de Cava e Moquetá.
  - Também pega Queimados leve (CEPs 26300 a 26389, 30 notas): Distrito Industrial e Centro.
- Pelos CEPs, a divisão fica assim:
  - 26000 a 26099 é o escaninho 32.
  - 26200 a 26299 é o escaninho 33.

**Regras no site (11/12):**
- Faixas de CEP: 26000 a 26099 vão para o 32, e 26200 a 26299 para o 33.
- O LTD0413 tem prioridade no 33, o centro de Nova Iguaçu.
- A EUX4596 virou Fiorino de produção: é a primeira chamada para nota leve (até 120 kg). Ela agora atende 32, 33 e 27 (Queimados).
- O KPC9A26 continua como apoio do 32.
- No 455 de 10/12:
  - O LTD ficou só no 33, com 12 notas e 3,2 t.
  - A EUX levou as notas leves do 27, do 32 e do 33.
- No 455 antigo:
  - O LTD ficou só no 33.
  - A Fiorino LRC4G26 deixou de sair, porque a EUX cobriu o 27 leve.
  - Notas forçadas: de 59 para 58.
- **Ajuste de 11/12 (Andrew): a LRC4G26 saiu do 27 e ficou livre.** As notas leves do 27 agora vão para a EUX4596.

## Correção do JJZ1F13 e carro "diverso" (11/12)

**JJZ1F13:** o Andrew explicou que ele fica sempre fixo nas coletas do alto de Caxias. Por isso saiu da roteirização de entregas e não pega nenhuma nota. O teto de 6 t foi removido. O 31 pesado agora vai para o KVI6930 ou para um carro diverso.

**Carro diverso (TOCO/TRUCK):** estudo de 6 romaneios de exemplo, de 04/11 a 24/11 (LCI9256 e KMS6F50).
- Cada carro faz de 2 a 6 entregas. Muitas notas podem ser do mesmo cliente, e as leves daquele cliente vão juntas.
- **LCI9256 (Ramos):**
  - Guanabara Diesel e Miriam Minas Rio (CEP 21030) saem sempre juntas.
  - Elas somam de 0,6 a 1,5 t reais e até 2,9 t cubadas.
  - Ele completa com 1 ou 2 entregas volumosas por perto: Accioly (Penha Circular), Mega Bastogne (Bonsucesso, 2,3 t), Casas Romeira (Penha, 0,5 t) e AMJ (Piedade, 3,5 t cubadas).
- **KMS6F50 (Recreio e Barra):** Líder Veículos (até 5 t cubadas), Bottino (3,2 t), Kobe e PBKids.
- **Regra do Andrew:** esse modelo vale para toda entrega pesada ou volumosa.

**Regras no site:**
- Entrega diversa é a parada (mesmo destinatário e endereço) cuja soma das notas dá 800 kg ou mais, contando o peso real ou o cubado, o que for maior.
- Essas paradas saem da rota fixa e vão para um TOCO ou TRUCK livre, que é o carro diverso.
- Ordem de montagem:
  1. As paradas de 3 t ou mais abrem carro primeiro.
  2. As demais entram por região, para o carro rodar perto.
  3. Uma parada nova entra num diverso já aberto da mesma região. Se não houver, abre outro TOCO/TRUCK. Só quando acabam os carros grandes é que ela entra em qualquer diverso com espaço.
- As notas leves da mesma parada vão juntas no diverso.
- Uma nota volumosa (acima de 250 kg ou 1,5 m³) que sobrou da rota fixa pode entrar num diverso da mesma região.
- Limite: até 6 entregas por TOCO/TRUCK, sem passar da capacidade.
- Se não houver TOCO/TRUCK livre, a parada volta para o caminho normal.
- Resultado no 455 de 10/12:
  - De 60 para 55 carros.
  - Nenhuma nota forçada e nenhum pedido de carro extra.
  - Os 8 carros grandes saíram agrupados por região: Ramos/Bonsucesso, Duque, Baixada etc.
- Resultado no 455 antigo:
  - Notas forçadas: de 51 para 15.
  - Pedidos de carro extra: de 9 para 6.
- **Correção (Andrew, 11/12): o JJZ1F13 volta a pegar entrega, mas só do tipo que aparece nos romaneios dele.**
  - Só pega nota do 31.
  - Pode levar nota pesada ou volumosa, nota agendada e as notas de ASICS, BMB, Castro e Sargento Ferragens, mesmo as leves.
  - Tem prioridade no Pilar e nas Chácaras Rio-Petrópolis (25230).
  - Teto de 6 t e 12 entregas, por causa da coleta.
  - Não recebe sobra de outras rotas.
  - Parada pesada do 31 que cabe no JJZ fica com ele, em vez de ir para um diverso.
  - No 455 de 10/12, o JJZ levou 7 notas (5,6 t), com Sargento, Castro, Cardão, BMB e ASICS. Ficaram 56 carros, sem nota forçada.
  - No 455 antigo, ficaram 9 notas forçadas e 6 pedidos de carro extra.

## Regra de prazo (Andrew, 11/12)

- Nenhuma nota com prazo futuro entra na programação, nem para completar espaço.
- Entram as vencidas, as que vencem hoje e as que vencem amanhã, porque a regra anterior dizia que essas nunca ficam.
- Também entram as agendadas para hoje ou amanhã, e as notas sem previsão.
- Prazo futuro é previsão de 2 dias ou mais à frente, sem agendamento e sem atraso. Essas notas aparecem na lista de fora com o motivo "Prazo futuro: não entra na programação".
- Saiu a exceção antiga, que deixava entrar a nota de prazo futuro parada havia 2 dias na filial.
- No 455 de 10/12:
  - Antes, 137 das 138 notas de prazo futuro iam em carro. Agora nenhuma vai.
  - De 56 para 54 carros.
- No 455 antigo:
  - Antes, 162 das 217 notas de prazo futuro iam em carro. Agora nenhuma vai.
  - De 66 para 62 carros.
  - Notas forçadas: de 9 para 6.
  - Pedidos de carro extra: de 6 para 3.

## Correção: carro fixo saindo da rota (Andrew, 11/12, print do CXA4J27 com notas de Bangu)

**Causa:**
1. As notas de Bangu, Padre Miguel e Realengo no CXA4J27 eram de prazo futuro. O plano do print foi gerado antes da regra nova de prazo. Com a regra nova, essas notas nem entram.
2. Num dia fraco, o 02 cabe numa Fiorino. Pela regra de trocar o 3/4 pela Fiorino e mandar o carro liberado reforçar uma região vizinha, o CXA saiu do 02 e foi ajudar o 06 (Bangu), que é da mesma região.
3. Havia outra regra que mandava sobra de um escaninho para o carro fixo de outro escaninho da mesma região, quando ele estava abaixo de 70% do peso.

**O que mudou:**
- Carro fixo não recebe mais sobra de outro escaninho só porque é da mesma região. Ele fica na rota dele.
- O carro liberado pela troca com a Fiorino só ajuda a região dele. Antes, sem vizinho para ajudar, ele podia ir até o Méier.
- Exceção: uma nota que não pode ficar (vencida ou que vence hoje ou amanhã) e não tem lugar pode ir no carro fixo de uma rota vizinha da mesma região. Isso evita pedir carro extra.
- No 455 de 10/12: nenhum carro fixo com nota de outra rota (antes eram 4), com 55 carros e nenhuma nota forçada.
- No 455 antigo:
  - Notas de outra rota em carro fixo: de 32 para 7, todas de rota vizinha.
  - Pedidos de carro extra: de 3 para 8.
- **Ajuste (Andrew, 11/12): o limite agora é o próximo dia útil, não mais "amanhã".**
  - Entram as notas com prazo ou agendamento até o próximo dia útil. O sistema pula sábado, domingo e feriado. Exemplo: na sexta 11/12, entra até segunda 14/12.
  - Nota que vence depois do próximo dia útil não entra.
  - Feriados cadastrados no site: 25/12/2026; e em 2027: 01/01, 20/01 (São Sebastião), 08 e 09/02 (Carnaval), 26/03 (Sexta-feira Santa), 21/04, 23/04 (São Jorge), 01/05, 27/05 (Corpus Christi), 07/09, 12/10, 02/11, 15/11, 20/11 e 25/12.
  - No 455 de 10/12, as 114 notas que vencem segunda entraram. Ficaram 56 carros, sem nota forçada.
  - No 455 antigo, entraram 180 notas que vencem segunda. Os pedidos de carro extra subiram para 14, porque o dia já era pesado.

## Volumosas com prazo estendido (Andrew, 11/12)

- A transportadora conseguiu mais 2 dias de prazo para entregas volumosas. Volumosa é nota acima de 250 kg ou 1,5 m³.
- Volumosa com prazo para hoje ou para o próximo dia útil (hoje, 11 ou 14/12) não é mais obrigatória. Se tiver espaço, ela sai. Se não couber sem estourar o carro, fica de fora com o motivo "Volumosa: prazo estendido +2 dias".
- Na hora de abrir espaço para nota obrigatória, ela é das primeiras a sair do carro. No carro, ela aparece com a etiqueta "volumosa +2 dias, pode sair".
- Continuam obrigatórias: volumosa vencida e volumosa agendada até o próximo dia útil.
- No 455 antigo:
  - Pedidos de carro extra: de 14 para 0.
  - Notas forçadas acima do limite: de 16 para 6.
  - 36 volumosas ficaram para depois.
- No 455 de 10/12 nada mudou, porque havia espaço para todas.

## Fechar carro extra passando as entregas para os fixos (Andrew, 11/12, caso de Niterói)

- **Caso:** no 03 abriu o HNF0A44 (3/4 livre), com 2 entregas e 618 kg, enquanto o KWF5B05 estava com 97% e a LLY8H41 com 51%.
- **Regra do Andrew:**
  1. Tirar as entregas pequenas do KWF e passar para a Fiorino LLY.
  2. Colocar a carga do HNF no KWF.
  3. Com isso, o HNF não sai.
- **No site, isso vale para qualquer rota.** Ao final da programação, para cada carro livre (não fixo, não Fiorino, não diverso nem dedicado):
  1. O site tenta passar cada entrega dele para o carro fixo da rota.
  2. Quando o fixo está cheio, ele passa as entregas pequenas do fixo (até 120 kg, parada de uma nota só) para a Fiorino fixa da rota, até abrir espaço.
  3. Se todas as entregas do carro livre couberem, o carro livre sai da programação.
  4. Se alguma não couber, nada é mexido.
  - Peso, cubagem, entregas, bairro e a regra da ponte Rio/Niterói são respeitados. Ninguém passa de 100%.
- **Conta do exemplo do print:**
  - O KWF tinha 1.448 kg de 1.500 kg.
  - A LLY tinha 253 kg de 500 kg, então caberiam no máximo uns 247 kg de entregas pequenas nela.
  - O KWF ficaria com cerca de 1.200 kg. Somando os 618 kg do HNF, chegaria a 1.819 kg, ou 121% da capacidade.
  - Com a capacidade cadastrada de 1.500 kg, o site mantém o HNF nesse caso.

## Bangu (escaninho 06) só no MTK7I78 (11/12)

Andrew: entregas de Bangu estavam entrando no CXA4J27 e no KVY7E89; a rota de Bangu é do MTK7I78.

- KVY7E89 tinha sido aprendido como fixo "02,06". Agora é fixo só no 02 (migração mBG corrige a frota salva).
- Nova lista NOESC: CXA4J27 e KVY7E89 nunca recebem nota do 06, nem como carro livre, reforço ou carro dedicado.
- Excesso do 06 que não cabe no MTK vai para outro carro livre (ex.: LQG1H30 no 455 antigo).
- Teste: 455 novo sem nota do 06 no CXA/KVY; a nota de 2.233 kg de Realengo (volumosa, +2 dias) fica fora e aparece na lista da rota 06. 455 antigo: forçadas 6, extras 0, sem mudança.

## Rota 03 (Niterói): São Lourenço e carros disponíveis (11/12)

Andrew: São Lourenço estava no KTJ5180, mas é dos outros carros; por enquanto a rota 03 só tem KWF5B05 e LLY8H41 disponíveis, sem HNF0A44; o que onerar os carros fica de fora para ele decidir.

- São Lourenço tem CEP 24030-xxx, dentro da faixa do Centro (24000-24039). Agora o bairro SÃO LOURENÇO não vai no KTJ5180 e pode ir no KWF5B05/LLY8H41.
- SOESC: notas do 03 só entram em KTJ5180 (Centro), KWF5B05 e LLY8H41. Nenhum outro carro (HNF0A44, livres, dedicados, reforço) pega 03.
- Notas antigas do 03 que não cabem não são mais forçadas acima do limite: ficam fora com o motivo "Rota 03 só tem ... e não cabe sem passar do limite: decida se inclui", e aparecem na lista da rota filtrada.
- Teste: 455 antigo, 2 notas do 03 ficam para decisão; 455 novo, 1. Forçadas e extras sem mudança nas outras rotas.

## Carrefour: carro dedicado só em Caxias (11/12)

Andrew: o Carrefour agendado com carro dedicado é só o de Duque de Caxias; nas demais rotas vai no carro da rota.

- DEDIC: entrada CARREFOUR agora exige cidade DUQUE DE CAXIAS (campo cid). Os outros Carrefour seguem a regra normal da rota.
- Teste: Carrefour simulado no 07 (Rio) foi no LLN4E96 junto da rota; Carrefour de Caxias (29) saiu sozinho no KPG6G23. Forçadas/extras sem mudança.

## Barra da Tijuca: Av. das Américas divide 07 e 08 (11/12)

Andrew: na Barra da Tijuca, abaixo de 12900 é rota 07 e acima é rota 08.

- Lido como o número na Av. das Américas (CEP não serve: 22790-702 vai do 12100 ao 15500).
- Regra no import: bairro Barra da Tijuca ou Recreio + endereço na Av. das Américas → número < 12900 = 07, ≥ 12900 = 08. Vale por cima do setor do SSW e da faixa de CEP. Outras ruas da Barra seguem como antes.
- 455 novo: "Das Américas 12100" (vinha 08) passou para 07; "Av. das Américas 7700" (vinha 10) passou para 07; 13850 em diante fica 08. Forçadas/extras sem mudança.

## Barra/Recreio pelo endereço, mesmo com setor 09 no CT-e (11/12)

Andrew: se o CT-e vem como rota 9, considerar o endereço: Recreio dos Bandeirantes é rota 08, Barra da Tijuca é rota 07.

- No import, para o Rio: bairro RECREIO → 08; bairro BARRA DA TIJUCA → 07 (CEP 22790-22792 e 22795-22799, que são Recreio, → 08). Vale por cima do setor do SSW (09, 15, 16, 25, 99...).
- Depois disso a regra da Av. das Américas (< 12900 = 07, ≥ 12900 = 08) decide.
- 455 antigo: 7 notas da Barra/Recreio que vinham como 09 (Ayrton Senna 2150/5500, José Silva de Azevedo Neto 200, Jorge Fontenelle) foram para 07/08. Forçadas 4→3 (notas 6→5), extras 0. 455 novo sem mudança nos totais.

## Taquara só no LJI9745/KWK7I47 (11/12)

Andrew: Taquara é do LJI9745 e do KWK7I47; tirar do LAF5468.

- Algumas notas de Taquara têm CEP na faixa da Freguesia (22740-22779), que é do LAF5468/LPZ9F54. Agora nota do 09 com bairro TAQUARA não entra nesses carros e pode entrar no LJI9745/KWK7I47.
- Teste: 455 novo, Taquara 12 no KWK7I47 e 6 no LJI9745 (antes 1 no LAF5468); 455 antigo, 9 no KWK7I47 e 8 no LJI9745 (Taquara de Caxias segue no 31). Forçadas/extras sem mudança.

## Ocorrências 50 (falta) e 53 (avaria) programam normal (11/12)

Andrew: pode programar normalmente ocorrência 53 (mercadoria avariada) e 50 (falta de mercadoria).

- OCR 50 e 53 passaram de "div" (divergência, fora da programação) para "prog" (entram como nota liberada).
- 455 novo: notas na programação 555 → 643, cargas 55 → 57, forçadas 0, extras 0.
- 455 antigo (dados velhos, muitas divergências paradas): 1256 → 1364 notas, forçadas 3 → 17 (29 notas), 9 pedidos de carro extra. Se pesar no dia a dia, dá para limitar por idade da ocorrência.

## KWF5B05 leva mais que 1.500 kg (11/12)

Andrew bipou no KWF5B05 sozinho as notas do KWF, do LLY8H41 e as vencendo: 25 CTRCs, 1.539 kg, 5,95 m³ (print do SSW).

- Capacidade do KWF5B05 passou de 1.500 para 1.600 kg (migração mKWF na frota salva). Cubagem segue 10 m³.
- Limite real ainda a confirmar com o Andrew.
- 455 novo: rota 03 cabe no KTJ5180 (Centro) + KWF5B05 (1.276 / 1.600 kg); LLY8H41 fica livre. Forçadas/extras sem mudança.

## Todas as rotas por CEP (14/12)

Andrew: refazer conduzindo todas as rotas por CEP, a partir dos romaneios de cada rota.

- Juntei os 303 PDFs da pasta do projeto e os romaneios dos lotes anteriores: 878 romaneios únicos, 13,5 mil notas.
- Para cada nota do romaneio, a rota é a do escaninho que o carro fez naquele dia (pelo setor corrigido do 455 quando a nota aparece no 455; senão pelo fixo da placa).
- Tabela CEP5 → rota: maioria de 60% ou mais, CEP com 2 notas ou mais. 481 CEPs, 99 faixas. Fallback por CEP4 (80% ou mais, 4 notas ou mais) só para CEP que não aparece nos romaneios. 34 CEPs sem maioria clara seguem o setor do SSW.
- No import: setor SSW → correção por bairro → CEP dos romaneios → CEPR (faixas confirmadas pelo Andrew) → Barra/Recreio (agora só para CEP 22600-22799) → CLIRULE.
- Tabela completa em rotas-por-cep.md.
- 455 novo: 51 notas no armazém mudam de rota (mais: 24→21 Coelho Neto/Guadalupe, 23→15 Estácio/Catumbi, 23→22 Cidade Nova). Totais parecidos (forçadas 7→7). 455 antigo: forçadas 27→24 carros (90→85 notas).

## Volumosas nos carros diversos agrupadas por CEP próximo (14/12)

Andrew: nas cargas volumosas dos carros diversos, priorizar entregas com CEP próximo (ex.: São João de Meriti com Nova Iguaçu).

- Regiões por CEP: A Centro/Tijuca/Zona Sul (200-205, 220-225); B Zona Norte 1 (206-211, 219); H Zona Norte 2 (212-216: Irajá, Madureira, Pavuna); C Barra/Jacarepaguá (226-229); D Zona Oeste (217-218, 230-239); E Niterói/SG (240-249); F Caxias/Magé (250-254, 256-259); G Baixada oeste (255 SJM, 260-269: Nova Iguaçu, Belford Roxo, Nilópolis, Mesquita, Queimados).
- Vizinhas: G↔H↔B↔A, G↔F, H↔D, C↔D/A, E↔A.
- Fila dos diversos: região com mais peso primeiro; dentro da região, paradas maiores primeiro.
- Encaixe: mesma parada → diverso da mesma região, no carro com CEP mais perto → diverso de região vizinha (se não houver carro grande livre, ou a região tiver pouco peso) → carro grande livre → qualquer diverso (último caso).
- 455 novo: MQS5G32 ficou com SJM + Nilópolis + Mesquita; LJA2E22 Caxias + Magé; diversos com no máximo regiões vizinhas. Forçadas 7→11 carros (12 notas), extras 12. 455 antigo: forçadas 27→22 carros (90→73 notas), extras 64→61.

## Magé fora dos diversos (14/12)

Andrew: esquecer Caxias + Magé no diverso; Magé pode ir no carro da rota.

- Escaninho 01 (Magé) não vai mais para carro diverso (NODIV), nem como volumosa de reforço. Magé virou região própria (CEP 259xx), sem vizinha.
- 455 novo: volumosas de Magé (1.567 kg, 638 kg, 260 kg) no QUV9F84 (3.498/3.500 kg); o excesso de notas pequenas foi para o KYP6F82 como reforço da rota. Diversos: LCI9256 SJM + Queimados + Nilópolis + Mesquita; LJA2E22 SJM + Queimados + Nova Iguaçu. Forçadas 12 carros (13 notas), extras 10.

## Novo 455 com local de entrega e peso real (14/12)

O 455 de 14/12 traz colunas novas: Local de Entrega, Endereco, Bairro, Cidade de Entrega, CEP de Entrega e Peso Real em Kg.

- Peso Calculado do SSW = maior entre peso real, cubagem × 300 e 3 kg (conferido nas 2.201 pendentes da RIO). Agora o site usa o **peso real** para o limite em kg e a cubagem (mínimo de 1 m³ a cada 300 kg reais) para o limite em m³. Sem a coluna, continua com o peso calculado.
- Endereço, bairro, cidade e CEP de **entrega** passam a valer para rota e paradas quando vêm no arquivo. 277 pendentes têm CEP de entrega diferente do destinatário (70 em outra cidade, ex.: Bangu → Centro de Niterói). Quando a cidade muda, o setor do SSW é ignorado e a rota sai do endereço de entrega.
- Local de entrega = Camilo dos Santos: nota fica retida como "retira na filial".
- 455 de 14/12: notas na programação 1.334 → 1.379, carros com forçada 18 → 8 (28 → 10 notas), pedidos de carro extra 23 → 11. Peso das liberadas: 231 t real contra 321 t calculado.

## Local de entrega com mesmo endereço do destinatário (14/12)

Andrew: NF 290 (Ministério Público do Trabalho, R. Santa Luzia 173, Centro do Rio) caiu no KWF5B05 (Niterói).

- No CT-e o local de entrega veio com cidade NITERÓI e CEP 24220-401 (Icaraí), mas o endereço é o mesmo do destinatário (Santa Luzia 173). Erro de cadastro no CT-e.
- Regra: se o endereço de entrega tem a mesma rua e número do destinatário, ou se o CEP de entrega é o genérico 20000-001, o site usa o endereço/CEP do destinatário. 12 notas no 455 de 14/12 caem nisso.
- NF 290 agora: rota 22 (Centro), JFQ4808. Totais: forçadas 10 → 11 notas (10 carros), extras 11.

## Região 02 por CEP, carga acima do peso com aviso, peso por nota (14/12)

Andrew: CEP 23020 a 23036 é Guaratiba (rota 02); Santa Cruz, Inhoaíba, Paciência e Cosmos vão juntos, sem olhar bairro; se não couber no carro daquele lado, colocar passando do peso e avisar; mostrar o peso de cada carga ao lado do CT-e e NF.

- CEPR (por cima da tabela dos romaneios): 23020-23036 → 02 (Guaratiba); 23056-23066 → 02 (Inhoaíba, Cosmos, Paciência); 23500-23599 → 02 (Santa Cruz, Sepetiba, Paciência). Inhoaíba 23056-23059 saiu do 05.
- Notas do 02 que sobram (exceto prazo futuro) vão para o carro fixo do 02 (CXA4J27; KVY7E89 só até o limite da Fiorino) mesmo passando do peso. Não vão mais para carro de outra região pela passada das antigas. O card mostra: "Rota 02 (Santa Cruz/Guaratiba): carga colocada passando do peso, conforme a regra da região".
- Peso de cada nota aparece ao lado de NF/CTRC no card, no arquivo para WhatsApp e na conferência de carregamento.
- 455 de 14/12: CXA4J27 1.850/2.400 kg, KVY7E89 447/500 kg, nenhuma nota do 02 fora (só 1 de prazo futuro). Teste com peso inflado: CXA4J27 recebe tudo e mostra o aviso.

## Rota 02: cada lado no seu carro, Bangu fora (14/12)

Andrew viu nota de Bangu e de Guaratiba no CXA4J27 (carro de Santa Cruz).

- Bangu: nota com bairro BANGU e CEP de Santa Cruz (Av. Santa Cruz 3805, CEP 23520-243 no CT-e). Bairro BANGU agora prevalece: vai para 06 (MTK7I78).
- Lados da rota 02: KVY7E89 = Guaratiba e Sepetiba (23020-23039, 23530-23549); CXA4J27 = Santa Cruz, Inhoaíba, Cosmos, Paciência (BRES '-@23020-23039,@23530-23549', migração mR02s).
- Notas do 02 só entram no CXA4J27 ou no KVY7E89 (SOESC). O que não cabe vai passando do peso no carro do seu lado, com aviso; nota de Guaratiba acima do limite da Fiorino (500 kg) vai no CXA4J27.
- 455 de 14/12: KVY7E89 526/500 kg (aviso), CXA4J27 1.750/2.400 kg; Bangu no MTK7I78; nenhum carro livre misturando 02 com outra rota.

## Endereço: CEP × bairro em todas as rotas, e botão para tirar nota do carro (14/12)

**Pedido:** verificar de fato se o endereço é de uma rota ou de outra (ex.: Bangu × Santa Cruz), valendo para qualquer rota; e ter uma opção para tirar do carro a nota que ficou passando do peso.

**Conferência de endereço**
- Na importação, o app compara a rota que o CEP indica (tabela de CEP dos romaneios + faixas confirmadas) com a rota que o bairro indica (regras de bairro + base de bairros).
- Quando as duas batem, nada muda.
- Quando divergem, o app procura a rua no histórico: 4.051 ruas de 18 cidades, tiradas dos 455 e dos romaneios. Só entram endereços em que o bairro combina com o CEP. Para cada rua, o histórico guarda qual rota atende cada faixa de numeração.
  - Se a rua (no número mais próximo, até 300 de distância) confirma o CEP ou o bairro, vale a rua. O card mostra "endereço conferido pela rua: rota X".
  - Se a rua não tem histórico ou aponta uma terceira rota, fica pelo CEP. O card mostra em vermelho "endereço a conferir: CEP rota X × bairro rota Y".
- As regras explícitas continuam por cima: Barra/Recreio, Av. das Américas e clientes dedicados.
- A regra fixa "bairro Bangu na 02 vai para 06" só vale quando a rua não decidiu.

**455 de 14/12**
- 83 notas liberadas tinham CEP e bairro apontando rotas diferentes.
- Em 67 a rua decidiu: 56 pelo CEP e 11 pelo bairro.
- 16 ficaram "a conferir", pelo CEP.
- A nota de Bangu com CEP de Santa Cruz foi para a 06: no histórico, aquele trecho da Av. Santa Cruz é Realengo/Bangu.
- A lista com os casos está nos arquivos do projeto e não vai para o repositório, porque tem dados de clientes.

**Tirar nota do carro**
- Cada NF no card tem um botão "✕ tirar". A NF sai do carro, o peso é recalculado e ela vai para "Ficaram para o próximo dia", onde "Colocar em..." a devolve para qualquer carro.
- As notas que estão passando do peso aparecem com a borda vermelha.
- Teste: no KVY7E89, que estava com 526/500 kg, tirar a nota forçada deixou o carro com 447 kg e sem aviso.

## Rota 02: cada nota sempre no carro do seu lado (14/12)
- **Pedido do Andrew:** a NF 310353 (CEP 23036, Guaratiba, 540 kg) estava no CXA4J27. "Final 36 é do carro de guaratiba, independente do peso."
- **Causa:** o passe da rota 02 não deixava nota acima de 120 kg ir para o KVY7E89 (limite de nota pesada em carro pequeno), então ela caía no carro de Santa Cruz.
- **Mudança:** quando um carro da 02 é do lado do CEP, a nota vai para ele mesmo passando do peso, com o aviso. A exceção de peso só vale quando nenhum carro é do lado.
- **Teste com o 455 de 14/12:** a 310353 foi para o KVY7E89, que ficou com 1.067/500 kg e o aviso de excesso. O CXA4J27 ficou com 1.209/2.400 kg, só com Santa Cruz, Inhoaíba, Cosmos e Paciência.

## KWF5B05 com muitas notas: divide com o LLY8H41 (14/12)
- **Pedido do Andrew:** o KWF5B05 ficou com 30 NFs. Quando for assim, dividir com o LLY8H41 para não pesar o trabalho de um carro só, mandando para o LLY as notas de menor volume.
- **Regra:** depois de montar as cargas, se o KWF5B05 tiver mais de 20 NFs, o app passa entregas para o LLY8H41. Começa pelas de menor número de volumes (e, no empate, menor peso) e move cada endereço inteiro, com todas as notas dele.
- **Para quando:**
  - os dois carros ficam com a mesma quantidade de NFs; ou
  - o LLY chega ao limite de peso ou de m³.
- **Continua valendo:**
  - as restrições do LLY;
  - só KTJ, KWF e LLY na rota 03.
- **Teste com o 455 de 14/12:**
  - antes: KWF5B05 com 30 NFs e 1.579 kg; LLY8H41 com 124 kg.
  - depois: KWF5B05 com 17 NFs e 1.501 kg; LLY8H41 com 16 NFs e 203 kg.
- O limite de 20 NFs é a constante KWFMAX.

## Rota 03 só com CEP de Niterói (14/12)
- **Pedido do Andrew:** tirar da rota 03 (Niterói) as entregas de Mangueira (CEP 20943) e Maré (CEP 21046).
- **Causa:** a tabela aprendida dos romaneios marcava esses CEPs como 03, porque o KWF5B05 levou notas deles em romaneios anteriores.
- **Correção:** a tabela aprendida só pode dar rota 03 para CEP de 24000 a 24999. Fora dessa faixa, a nota segue pelo bairro.
- O índice de ruas foi refeito com a mesma trava.
- **Resultado no 455 de 14/12:**
  - Mangueira foi para a rota 12 e Maré para a 25.
  - KWF5B05 ficou com 1.409 kg e LLY8H41 com 230 kg.
  - Cinco carros ganharam nota forçada que não tinham antes (o total foi de 14 para 17 notas):
    - LTD0413 subiu de 125% para 127%.
    - LQA4I43 subiu de 105% para 120%.
    - LAF5468 passou a ter 2 notas forçadas.

## Fonseca (Niterói) é da rota 03 (14/12)
- **Pedido do Andrew:** a entrega de Fonseca estava no LIE6F12 e deve ir no KWF5B05.
- **Causa:** a tabela aprendida dos romaneios ligava os CEPs 24130 a 24149 à rota 04. A Alameda São Boaventura também aparecia como rota 04 no histórico de ruas.
- **Correção:** nova faixa confirmada, CEP 24120 a 24139 (Fonseca) vai para a rota 03. Ela vale por cima da tabela aprendida e o índice de ruas foi refeito.
- **Fora da correção:** Baldeador e Caramujo (24140 em diante) continuam na rota 04.
- **Teste com o 455 de 14/12:** a nota foi para o KWF5B05, que ficou com 1.383 kg. O LLY8H41 ficou com 258 kg.

## Ocorrência 14 (aguardando agendamento) fica retida até agendar (14/12)
- **Pedido do Andrew:** a NF 137129 estava sendo programada, mas tem ocorrência 14 (aguardando agendamento pelo cliente). Nota com ocorrência 14 não pode entrar na programação.
- **O que já acontecia:** quando a última ocorrência no 455 é 14, a nota já fica retida. No 455 de 14/12, as 122 notas com última ocorrência 14 estavam retidas.
- **Causa no caso da 137129:** no 455 de 14/12 a última ocorrência dela é 57 (conferência de plataforma, 14/12). O 455 só traz a última ocorrência, então a 57 apagou a 14 e o app não sabia do agendamento pendente.
- **Correção:**
  - O app grava quando uma nota já teve ocorrência 14.
  - Nas importações seguintes, ela continua retida mesmo que a última ocorrência passe a ser outra (57, 59 etc.). O motivo mostrado é "teve ocorrência 14 e ainda não veio a 15 de agendada".
  - Só libera quando chega uma 15 (agendada), 31 (entrega programada) ou uma ocorrência de entrega.
- **Teste:** importei um 455 com a 137129 na ocorrência 14 e depois o 455 real, com a ocorrência 57. Ela continuou retida.
- **Limite:** se a 14 nunca apareceu em nenhum 455 importado no app, ele não tem como saber dela.

## Agendada só entra no dia do agendamento (14/12)
- **Pedido do Andrew:** nota agendada só pode ir para entrega no dia em que foi agendada. Em qualquer outro dia, fica fora da programação.
- **Como era:** entrava toda nota com agendamento até amanhã, inclusive as de datas que já passaram.
- **Como ficou:**
  - O dia da entrega é o próximo dia útil (a programação é feita à noite para entregar no dia seguinte, pulando fim de semana e feriado).
  - Agendada para esse dia: entra, com prioridade.
  - Agendada para depois: fica retida com o motivo "Agendada p/ X: só entra na programação desse dia".
  - Agendamento que já passou (inclusive hoje): fica retido com o motivo "passou do dia, reagendar".
  - O botão "Liberar" continua forçando a entrada, se precisar.
- **455 de 14/12** (entrega em 15/12):
  - 42 agendadas para 15/12 entram.
  - 60 agendadas para datas futuras ficam retidas.
  - 32 com agendamento vencido (de 23/11 a 14/12) agora ficam retidas. Antes elas entravam.
  - Notas na programação: de 1.377 para 1.356.
  - Notas forçadas: de 17 para 13.

## Comprovante retido vai no carro sem peso nem cubagem (15/12)
- **Pedido do Andrew:** a nota com comprovante retido entra no carro para coletar o comprovante. Ela não pode somar peso nem cubagem, porque o motorista leva só a nota para o cliente assinar.
- **Regra:** na importação, a nota com última ocorrência 03 (entrega realizada, comprovante retido) fica com peso 0 e m³ 0.
  - Ela continua sendo uma parada do carro e mantém a tag "coletar comprovante retido".
  - No card, aparece "só comprovante · 0 kg".
  - O peso original fica guardado em pesoNF e m3NF.
- **455 de 14/12 (gerado em 15/12):**
  - 43 notas liberadas com comprovante retido deixaram de somar cerca de 23 t nas cargas.
  - Notas programadas: de 1.465 para 1.473.
  - Notas forçadas: de 12 para 10.

## Bangu só no MTK7I78 (16/12)
- **Pedido do Andrew:** Bangu estava saindo no HOA1G36 (Campo Grande). Bangu tem que ir no MTK7I78.
- **Causa:** o MTK7I78 bate o limite de 45 entregas e a sobra da rota 06 ia para os carros vizinhos (HOA1G36, PVC3J98, HNF0A44), inclusive notas de Bangu.
- **Correção:**
  - O HOA1G36 não recebe mais nenhuma nota da rota 06.
  - Depois de montar as cargas, toda nota de bairro Bangu que caiu em outro carro vai para o MTK7I78. Em troca, o MTK cede uma nota da 06 de outro bairro (Realengo, Padre Miguel, Sulacap etc.), a de peso mais parecido, para o carro que perdeu a nota de Bangu.
- **455 de 14/12:**
  - As notas de Bangu estão todas no MTK7I78: 2.443/3.500 kg, 44 entregas.
  - O PVC3J98 ficou com Jardim Sulacap e Magalhães Bastos.
  - O HNF0A44 ficou com Senador Camará, Padre Miguel, Vila Militar, Deodoro e Realengo.

## CEP × endereço de entrega: vale o endereço (16/12)
- **Pedido do Andrew:** sempre conferir o CEP com o endereço de entrega. Se forem diferentes, considerar o endereço.
- **Exemplos dele:**
  - JDF912834-4: Av Santa Cruz 3805, Bangu, mas com CEP de Santa Cruz.
  - SPO926533-3: R Silva Cardoso 711, bairro digitado "BARNGU", mas com CEP 23080 de Campo Grande.
- **Regra nova (na importação):**
  - Rota do CEP: tabela de CEP.
  - Rota do endereço: a rua no histórico de entregas. Sem histórico da rua, vale o bairro.
  - O bairro agora aceita erro de digitação de uma letra (BARNGU → BANGU).
  - Quando CEP e bairro apontam rotas diferentes (ou o bairro é desconhecido e a rua aponta outra rota), vale o endereço.
  - Exceção: se o CEP estiver numa faixa que você confirmou (Guaratiba 23020-23036, Santa Cruz, Fonseca), só a rua muda a rota, não o bairro sozinho. Assim a 310353 (CEP 23036, bairro Campo Grande) continua no carro de Guaratiba.
- **No card:**
  - Tag vermelha "CEP ≠ endereço: CEP rota X → endereço rota Y" quando o endereço mudou a rota.
  - "endereço conferido: rua confirma CEP" quando a rua confirmou o CEP.
- **455 de 14/12:**
  - 82 notas com CEP e endereço divergentes.
  - Em 18 o endereço mudou a rota.
  - Em 64 a rua confirmou o CEP.
- **SPO926533-3** não está nesse arquivo. Pela base de ruas, R Silva Cardoso é rota 06, então ela vai para Bangu/MTK7I78.

## Inhoaíba (Estrada Carvalho Ramos) saindo no HOA1G36 (16/12)
- **Relato do Andrew:** USIPREC (nº 957) e YELUM (nº 256), na Estrada Carvalho Ramos, Inhoaíba, saíram no HOA1G36. Inhoaíba é região do CXA4J27.
- **Causa:**
  - O CEP 23073-540 ficou marcado como rota 05 (Campo Grande) na tabela aprendida dos romaneios, porque essas notas já saíram em carro de Campo Grande.
  - O bairro (Inhoaíba) dava rota 02.
  - A conferência pela rua "confirmou" o CEP. Só que a Carvalho Ramos só tem histórico nesse mesmo CEP, então a rua apenas repetia o CEP e não servia de prova.
- **Correção:**
  - Ruas cujo histórico tem um único CEP não contam mais para confirmar o CEP da própria nota.
  - Nesses casos vale o bairro do endereço de entrega, como o Andrew pediu.
- **Resultado no 455 de 14/12:**
  - As notas da Carvalho Ramos foram para a rota 02.
  - Agora o endereço muda a rota em 42 notas (antes eram 18). Os novos casos são principalmente Cidade Nova/Gamboa (22 → 23), Catumbi (15 → 23), Irajá (21 → 24), Cascadura (14 → 21) e Gardênia Azul/Vargem Grande (09 → 10/11).
  - A lista completa está em relatorios/cep-x-endereco-16-12.csv, que fica só nos arquivos do projeto.

## Mesmo cliente no mesmo carro; Av. das Américas 22640 no GOS1E13 (16/12)
- **Pedido do Andrew:** juntar o mesmo cliente no mesmo carro.
  - Caso real: CJOFF Tapetes (Av. Ayrton Senna 2150) saiu metade no LLN4E96 e metade no GOS1E13.
- **Regra:** depois de montar as cargas (e depois da regra de Bangu), as notas do mesmo destinatário com o mesmo CEP (5 dígitos) que caíram em carros diferentes são juntadas.
  - Vão para o carro que já leva a maior parte do peso desse cliente.
  - Esse carro precisa poder atender a rota e a faixa de CEP de todas as notas.
  - Se o cliente for de Bangu, o carro é sempre o MTK7I78.
- **LLN4E96:** deixa de atender a Av. das Américas (CEP 22640) e fica só com 22770 a 22794 (Ayrton Senna e arredores). A 22640 fica com o GOS1E13. A mudança vale também para a frota já salva no navegador.
- **JDF913483-2** (Av. das Américas 4200, Barra Shopping, com CEP 20051 do Centro): a rua aponta rota 07, então ela já vai para a Barra desde a regra de CEP × endereço.
- **455 de 14/12:**
  - Nenhum cliente ficou dividido, exceto a Amazon de Belford Roxo (LCM7B99 e KPG6G23), em que nenhum dos dois carros pode levar todas as notas.
  - As 16 notas da Américas 22640 foram para o GOS1E13.

## Barra Shopping: LLN4E96 até 150 kg, acima no GOS1E13 (16/12)
- **Pedido do Andrew:** o Barra Shopping é do LLN4E96. Se a mercadoria passar de 150 kg, vai no GOS1E13.
- **Como o app reconhece o Barra Shopping:**
  - "BARRA SHOP" (ou "BARRASHOP") escrito no bairro, no endereço ou no local de entrega; ou
  - endereço na Av. das Américas nº 4666.
- **Regra:** soma o peso de cada cliente (destinatário) no shopping.
  - Até 150 kg: vai no LLN4E96.
  - Acima de 150 kg: vai no GOS1E13.
  - A regra vale por cima da faixa de CEP dos dois carros. O limite de peso está na constante BSKG.
- **455 de 14/12:**
  - GOS1E13: Arezzo (1.426 kg), Atlântico Calçados (416 kg), Ri Happy (215 kg).
  - LLN4E96: Asics, C3P (lançada como "Barra Shoping" nº 4200), Heyluli, Kaslo e Oriental Square.

## Visual no modelo do ACT e arrastar e soltar (16/12)
- **Pedido do Andrew:** deixar o roteirizador no mesmo modelo do ACT (mandou um vídeo), ágil na hora de mexer.
- **O que mudou na tela:**
  - O menu de cima virou um menu lateral, como no ACT. Ele tem busca ("Procurar no menu", Enter abre a tela encontrada) e recolhe com o botão ≡: fica só com os ícones, e o app lembra a escolha.
  - O cabeçalho ganhou uma barra verde no título e duas etiquetas com horário: **IMPORTADO** (hora do 455) e **PROGRAMAÇÃO** (hora em que foi gerada).
  - Os cards de indicadores continuam com a barra de "do armazém" (como a "representatividade" do ACT).
  - No celular, o menu vira uma barra de ícones no topo.
- **Arrastar e soltar** (na Roteirização):
  - Arrastar uma entrega inteira ou uma NF sozinha e soltar em outro carro.
  - Ao arrastar, aparece embaixo a área "Solte aqui para tirar da programação".
  - A borda verde tracejada mostra em qual carro a nota vai cair.
  - Os botões ↑ ↓, "Mover para..." e "✕ tirar" continuam funcionando.
- **Correção:** com os dados de exemplo, gerar a programação dava erro (carro vazio criado pela regra de Bangu). Agora o app remove os carros vazios antes de montar as cargas.

## Site travando: tela mais leve (16/12)
- **Relato do Andrew:** o site travava ao rolar a tela, ao importar e ao trocar de tela.
- **Causa:** cada entrega da Roteirização tinha a lista "Mover para..." montada com todos os carros, cerca de 70 opções. Com o 455 real eram mais de 1.400 listas, o que dava 7,8 MB de página e 117 mil elementos. Também pesavam:
  - a busca de nota, que percorria a lista inteira a cada consulta;
  - o efeito de vidro (desfoque) no menu lateral, refeito a cada rolagem.
- **Correção:**
  - A lista de carros do "Mover para..." / "Colocar em..." só é montada quando você clica nela.
  - A busca de nota por CTRC usa um índice.
  - Tirei o desfoque do menu e dos painéis.
  - Os cards de carro fora da tela não são desenhados até você rolar até eles.
- **Medido no navegador, com o 455 de 14/12:**

| Ação | Antes | Depois |
|---|---|---|
| Gerar programação | 10,5 s | 1,0 s |
| Trocar de tela | 5,1 s | 0,8 s |
| Mover entrega | 2,5 s | 0,4 s |
| Rolar 10 vezes | 3,3 s | 0,6 s |
| Tamanho da página | 7,8 MB | 1,6 MB |

## Barra da Tijuca: divisão GOS1E13 × LLN4E96 × KMY5448 pelos romaneios de 16/12
- **Pedido do Andrew:** "Acredito que você esteja misturando a barra da tijuca". Ele mandou os romaneios reais de hoje: GOS1E13 (RIO199663), LLN4E96 (RIO199685) e KMY5448 (RIO199711).
- **O que os romaneios mostram:**
  - **GOS1E13 (rota 07):** Barra praia e Jardim Oceânico (Lúcio Costa, Olegário Maciel, Pedro Lago), Joá, Itanhangá, Est. da Barra da Tijuca e Av. das Américas 500 a 4200 (Village Mall 3900, nº 2000, Centro Empresarial 4200), CEPs 22611 a 22641 e 22753.
  - **LLN4E96 (rota 07):** Ayrton Senna e Jacarepaguá-Barra (CEPs 22775 e 22793: Jorge Curi, Vilhena de Morais, Ermanno Dallari) e Av. das Américas 4666 (Barra Shopping), 5000, 7777 e 8585.
  - **KMY5448 (rota 08):** Recreio, com Av. das Américas a partir de 13850 (15500 Américas Shopping, 17777, 19021), Salvador Allende e Alfredo Balthazar.
- **Regra nova:**
  - Depois de montar as cargas, toda nota da rota 07 é separada assim:
    - **Av. das Américas:** número de 4400 a 12899 vai para o LLN4E96 (constante AMLLN); abaixo de 4400 vai para o GOS1E13.
    - **Sem número da Américas:** CEP 22775-22779 ou 22793-22794 vai para o LLN4E96; o resto vai para o GOS1E13.
  - Se o LLN encher (1.500 kg), o que não couber fica no GOS. A ordem é por prioridade.
  - A regra de Américas ≥ 12900 na rota 08 (KMY5448) continua igual.
- **Barra Shopping:** é só a Américas 4666. Até 150 kg por cliente vai no LLN e acima disso vai no GOS. A nota com bairro "BARRA SHOPING" e número 4200 (escritórios) agora segue o número e vai para o GOS, igual ao romaneio.
- **455 de 14/12:**
  - LLN4E96 com 1.484/1.500 kg: Ayrton Senna, Abelardo Bueno, Jorge Curi, Américas 7607/7807, lojas do Barra Shopping até 150 kg.
  - GOS1E13 com 3.747/3.500 kg: Barra praia, Américas até 4200, Itanhangá, clientes do Barra Shopping acima de 150 kg e a sobra que não coube no LLN (Américas 5000, Ayrton Senna 2150, Adolpho de Vasconcellos).

## José Silva de Azevedo Neto e Península no LLN4E96 (16/12)
- **Relato do Andrew:** Av. José Silva de Azevedo Neto 200 e Av. das Acácias da Península 60 são do LLN4E96, mas apareceram no carro do Recreio.
- **Causa:** a separação GOS × LLN só trocava notas entre esses dois carros. Uma nota da rota 07 que caía em outro carro (por exemplo, como reforço no KMY5448) ficava lá. A José Silva de Azevedo Neto também vem com setor 9 no SSW e CEP 22775, que não estava na tabela de CEP.
- **Correção:**
  - Endereço com "José Silva de Azevedo Neto" ou "Península", ou CEP 22776, é sempre da rota 07.
  - Toda nota da rota 07 que estiver em outro carro vai para o carro da sua zona: LLN4E96 (Américas 4400-12899, CEP 22775-22779 ou 22793-22794) ou GOS1E13 (o resto).
  - Se o carro da zona estiver cheio, a nota vai para o outro carro da Barra.
  - Se os dois estiverem cheios, ela vai para o carro da zona mesmo assim, passando do peso e com aviso.
- **455 de 14/12:** as duas ruas já estavam na rota 07. O LLN ficou cheio (1.484/1.500 kg), então a Acácias da Península foi para o GOS1E13. Dá para arrastar para o LLN se preferir.
- **Teste descartado:** colocar todo o CEP 22775 como rota 07 foi testado e descartado, porque levava para a Barra 16 notas de Jacarepaguá/Barra Olímpica (Abelardo Bueno, Adalgisa Colombo etc.) que são da rota 09.

## Av. Jornalista Tim Lopes no GOS1E13 (16/12)
- **Pedido do Andrew:** a Av. Jornalista Tim Lopes 255 é do GOS1E13.
- **Regra:** a Tim Lopes é sempre da rota 07 e sempre da zona do GOS1E13, mesmo que o CEP ou o número caiam na faixa do LLN.
- **Onde ajustar:** a lista de ruas que são sempre do GOS está na constante GOSRUA.
- **455 de 14/12:** as 2 notas da Tim Lopes 255 ficaram no GOS1E13.

## Barra/Recreio calibrada com o histórico de romaneios (16/12)

Base: 55 romaneios históricos (KMY5448 20, GOS1E13 18, LLN4E96 17; 1340 entregas).

- **Av. das Américas** — GOS até o nº 4453; Barra Shopping (4666) dividido (regra de 150 kg); LLN de 4790 a 11889; KMY a partir do 12100. Ajustes: faixa do LLN passou de 4400–12899 para **4454–12099**; a virada 07→08 (Barra→Recreio) passou de 12900 para **12100**.
- **Números com ponto de milhar** ("5.000", "7.607", "12.100") eram lidos como 5, 7 e 12 e caíam no carro errado. Agora o ponto é ignorado (Américas, Barra Shopping e índice de ruas).
- **Av. Lúcio Costa** — até ~9600 sempre GOS (mesmo com CEP 22795); Recreio (17000+) KMY. Regra: Lúcio Costa < 12000 → 07, ≥ 12000 → 08.
- Confirmado pelo histórico: Ayrton Senna, Jorge Curi, Rachel de Queiroz, Nelson Mufarrej, Ermanno Dallari, Cândido Portinari, J. Silva de Azevedo Neto → LLN (CEP 22775/22793); Olegário Maciel, Armando Lombardi, Min. Ivan Lins, João Carlos Machado, Afonso Arinos, Einstein, Joá, Itanhangá → GOS; Wilfred Penha Borges, Salvador Allende, Pontal, Leon Eliachar, Benvindo de Novaes → KMY.
- Acerto da regra GOS×LLN sobre o histórico: 749 de 792 entregas (95%). O que sobra é Américas sem número (S/N, CEP 22640-102/902, que o histórico mostra nos dois carros).

## Jacarepaguá (09/10/11): LAF5468 + LPZ9F54 × LJI9745 + KWK7I47 pelo histórico (16/12)

Base: 60 romaneios (LAF 18, LJI 17, LPZ 14, KWK 11). Os quatro carros formam duas duplas fixas:
- **Lado A — LAF5468 (3/4) + LPZ9F54 (Fiorino):** Freguesia, Pechincha, Anil, Gardênia, Cidade de Deus, Curicica/Abelardo Bueno, Ayrton Senna, Adalgisa Colombo (CEP 22741–22779), mais Comendador Siqueira e Pacoti.
- **Lado B — LJI9745 (3/4) + KWK7I47 (Fiorino):** Taquara, Tanque, Praça Seca, Boiúna, Rio Grande (22710–22740), Camorim, Vargens (22780–22789), e em qualquer CEP: **Estrada dos Bandeirantes, Tindiba (22740), Coronel Pedro Correa, Leonardo Vilasboas, Jaime Poggi, Aroazes, General Miguel Ferreira**.
- Nos dias em que um Fiorino não rodou, o outro cobriu os dois lados; esses dias ficaram fora da conta.

Regra no roteirizador: tabela de ruas (com tolerância a 1 letra de erro de digitação) + CEP; depois da distribuição, a nota que caiu no lado errado vai para o carro certo (3/4 primeiro, depois Fiorino) se couber em peso e entregas. A faixa do lado A passou de 22740–22779 para 22741–22779 (22740 é Tindiba, lado B).

Acerto contra o histórico: regra antiga 734/831 (88%); nova 791/831 (95%) testando cada dia sem ele no aprendizado, 806/831 (97%) com o histórico todo. As 25 que sobram são ruas que o próprio histórico mandou para os dois lados (Abelardo Bueno, Tindiba 685, Bruno Giorgi, Miguel Salazar) — lista em relatorios/jacarepagua-divergencias-historico.csv. Na base de 14/12: 85 de 86 notas no lado certo; a que sobra (Bandeirantes 2487, 169 kg) não coube no LJI/KWK cheios.

## Filtro "Previsão de entrega até" (18/12)

Na tela Roteirização, ao lado de "Gerar programação", tem o campo **Previsão de entrega até**. Com uma data escolhida, só entram notas com Previsão de Entrega (coluna do 455) até esse dia, inclusive. As que vencem depois ficam fora com o motivo "Previsão de entrega DD/MM, depois do limite DD/MM". Única exceção: nota agendada pelo cliente para o próprio dia da programação. Com o campo vazio (✕ limpa), vale a regra de antes (até o próximo dia útil). Uma data que já passou é ignorada. Teste na base de 14/12: sem limite 1363 NFs programadas; limite 15/12 igual; limite 17/12 1485 NFs, e nenhuma com previsão depois de 17/12.
