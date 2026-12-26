# Diário do projeto — Formação em Economia

Registro curto de cada sessão: o que foi feito, decisões e pendências. Entradas mais recentes no topo.

## 26/12/2026 — MAT-M02 a MAT-M09 (fim do mestrado de Matemática)

**Feito** (oito capítulos, status rascunho, escritos na ordem dos pré-requisitos: M07, M02, M08, M09, M03, M04, M05, M06; leituras padrão mais referências novas: Horn–Johnson, Golub–Van Loan, Trefethen–Bau, Magnus–Neudecker, Stock–Watson (2002), Topkis, Milgrom–Shannon, Milgrom–Segal). Com eles, o nível de mestrado da Parte 1 está inteiro escrito (MAT-M01 a MAT-M10), e todas as promessas feitas pelos capítulos anteriores (Sylvester, Lagrange geral, função implícita, envelope, Berge, Kakutani, Picard–Lindelöf, teoria espectral) foram cumpridas.

- **MAT-M07** *Sequências de funções: convergência uniforme e equicontinuidade*:
  - convergência pontual × uniforme e os três contraexemplos; continuidade, integração e derivação no limite; teste M e séries de potências (derivação e integração termo a termo);
  - $C_b(S)$ como espaço de Banach e o teorema do ponto fixo de Banach (com as duas cotas); Dini; equicontinuidade e Arzelà–Ascoli (prova diagonal completa, as duas direções); Weierstrass por polinômios de Bernstein;
  - condições de Blackwell e o operador de Bellman como contração; continuidade da função valor via subconjunto fechado.
  - Aplicação: iteração da função valor no modelo de crescimento com $\beta$ calibrado pelo juro real ex post (meta Selic 432 e IPCA 433, desde 2004). Interativos: pontual × uniforme (cinco sequências) e iteração de Bellman com a cota de Banach.
- **MAT-M02** *Álgebra linear II: autovalores, decomposições e formas quadráticas*:
  - autovalores, traço e determinante, diagonalização (multiplicidades); Schur, Cayley–Hamilton, raio espectral (norma adaptada, Gelfand, série de Neumann), Jordan (admitida);
  - teorema espectral, Rayleigh e Ky Fan; definição por autovalores, **critério de Sylvester com prova** (paga a promessa do MAT-G07), semidefinição por todos os menores principais;
  - Cholesky, QR (unicidade via Cholesky), SVD, normas e Eckart–Young (norma 2 provada); matrizes de projeção; cálculo matricial (inclui $\partial\log\det$); matrizes estocásticas e Perron–Frobenius (admitido).
  - Aplicação: componentes principais dos nove grupos do IPCA (SIDRA 7060) e reconstrução do índice com um e dois componentes como medida de núcleo. Interativos: o que uma matriz $2 \times 2$ faz com o plano (com crescimento transitório) e componentes principais em 2D.
- **MAT-M08** *Conjuntos convexos e separação*:
  - variedades afins, operações, Carathéodory (e o caso cônico: cones finitamente gerados são fechados), interior relativo e princípio do segmento;
  - projeção não expansiva; separação de ponto e convexo fechado, hiperplano suporte, separação de convexos (estrita com compacto);
  - Farkas, Gordan, Stiemke; teorema fundamental da precificação de ativos com estados finitos; segundo teorema do bem-estar (prova completa por separação).
  - Aplicação: preços de estado e intervalo de preços sem arbitragem de uma opção de dólar (PTAX 1 e Selic 432), binomial × trinomial, por programação linear. Interativos: separação disco–polígono e arbitragem com três ativos.
- **MAT-M09** *Funções convexas e subdiferencial*:
  - valores estendidos, epígrafo, Jensen; operações (supremo, composição, minimização parcial; lucro convexo, dispêndio côncavo); lipschitzianidade local (prova completa);
  - monotonia do gradiente e convexidade forte; quase-concavidade (com a caracterização diferencial provada);
  - derivada direcional, subdiferencial (não vazio, compacto, fórmula do máximo), Jensen probabilístico (paga a promessa do EST-G03), regra da soma, cone normal e condições de otimalidade $\vb 0 \in \partial f + N_C$; limiar suave.
  - Aplicação: custo de bem-estar das flutuações à la Lucas com o PIB trimestral (SGS 22109, filtro HP), fórmula lognormal × distribuição empírica. Interativos: subgradientes e Jensen/equivalente certo.
- **MAT-M03** *Otimização com restrições de desigualdade e dualidade*:
  - Fritz John **por penalização (McShane)** — sem função implícita, o que dá também uma prova do Lagrange geral do MAT-G07; KKT sob MFCQ/LICQ; a cúspide de Kuhn–Tucker;
  - suficiência (concavidade e Arrow–Enthoven, provado); condição suficiente de segunda ordem com prova;
  - dual lagrangiano, dualidade fraca, forte com Slater (separação), pontos de sela, sensibilidade (multiplicador como supergradiente da função perturbação); dualidade de programação linear por Farkas.
  - Aplicação: consumo no ciclo de vida com restrição de crédito, juro real médio (432/433), multiplicadores recuperados pela equação de Euler com desigualdade. Interativos: demanda com racionamento (decomposição do gradiente) e folga de dualidade.
- **MAT-M04** *Estática comparativa: função implícita, envelope e teorema do máximo*:
  - função inversa **pelo ponto fixo de Banach** (método das cordas), função implícita, espaço tangente e condição de segunda ordem necessária (fecha a pendência do MAT-M03);
  - envelope de Milgrom–Segal e versão com restrições (jacobiano do sistema KKT invertível); Hotelling, Shephard, Roy;
  - hemicontinuidade (caracterizações sequenciais provadas), teorema do máximo de Berge; estática comparativa monótona (Topkis, caso escalar).
  - Aplicação: fração ótima em dólar de uma carteira Selic × dólar (PTAX 1, Selic 432), com $\dd\theta^*/\dd\gamma$ pela função implícita e $V'(\gamma)$ pelo envelope conferidos por diferenças finitas. Interativos: dobra de um conjunto de nível e custos de curto e longo prazo.
- **MAT-M05** *Correspondências e teoremas de ponto fixo*:
  - contrações iteradas e com parâmetros; lema de Sperner (contagem de portas), Brouwer (por Sperner, e para convexos compactos via projeção), Kakutani (interpolação afim), Schauder (projeção de Schauder), Tarski;
  - existência do equilíbrio de Nash (prova completa; o MIC-G05 enunciava como admitido) e do equilíbrio walrasiano (lema de Gale–Nikaido–Debreu).
  - Aplicação: equilíbrio geral de trocas com três bens calibrado pelos pesos do IPCA (SIDRA 7060), calculado por um algoritmo simplicial (rotulação de Sperner), e choque de oferta de alimentos. Interativos: rotulação de Sperner no triângulo e melhores respostas em jogos $2 \times 2$.
- **MAT-M06** *Sistemas dinâmicos: estabilidade, linearização e diagramas de fase*:
  - Picard–Lindelöf por Banach (paga as promessas do MAT-G08 e do EST-D04), Gronwall, dependência contínua, Peano (esboço por Schauder);
  - exponencial de matrizes, retratos de fase planos; estabilidade pela linearização (discreto: norma adaptada; contínuo: equação de Lyapunov), Hartman–Grobman e variedade estável (admitidos), método direto de Lyapunov;
  - Ramsey e o braço estável; condições de Blanchard–Kahn (caso diagonalizável provado); princípio de Taylor como exercício.
  - Aplicação: VAR(1) de inflação em 12 meses e Selic (433/432): raio espectral, meia-vida, estado estacionário implícito, diagrama de fase e respostas a impulso de forma reduzida. Interativos: retratos de fase com o plano traço–determinante e diagrama de Ramsey.
- Cada capítulo tem laboratório, 7 a 9 exercícios resolvidos e 12 a 15 flashcards.
- Admitidos: Stone–Weierstrass e a derivação no limite sem $C^1$ (M07); teorema fundamental da álgebra, Jordan, matrizes normais, Eckart–Young em Frobenius, Perron–Frobenius (M02); separação própria (Rockafellar 11.3) e Hahn–Banach (M08); diferenciabilidade quando o subdiferencial é unitário e Rademacher (M09); equivalência hessiana orlada × hessiana no tangente e o teorema completo da PL (M03); Topkis multidimensional (M04); existência de subdivisões finas, teorema de Mazur, completude do reticulado de pontos fixos de Tarski (M05); Hartman–Grobman, variedade estável, intervalo maximal (M06).
- Infraestrutura: oito referências novas no `referencias.bib`. Correção no EST-D01: a busca de valores iniciais do modelo de Hamilton (`search_reps`) usava o gerador global do NumPy sem semente, e, com os dados reais, alguns sorteios levavam o EM a soluções de fronteira (probabilidade de transição 0 ou 1) que derrubavam o suavizador na CI (SVD sem convergência). Agora a estimação parte de valores iniciais fixos, só aceita soluções interiores em que o suavizador funciona e, se preciso, tenta buscas aleatórias com sementes fixas; se nada servir, o capítulo informa em vez de quebrar.

**Pendências**

- [ ] David conferir no site as aplicações com dados reais, testadas aqui só com dados sintéticos: SIDRA 7060 (M02 e M05 — os pesos e as variações dos grupos), PTAX 1 (M08 e M04 — o retorno em excesso do dólar sobre a Selic tem sinal e magnitude razoáveis?), PIB 22109 (M09) e Selic/IPCA 432/433 (M07, M03, M06 — os autovalores do VAR são complexos com oscilação visível?).
- [ ] David revisar MAT-M02 a MAT-M09, em especial as provas de Arzelà–Ascoli, Sylvester, Fritz John por penalização, função inversa por Banach, Kakutani e Schauder, linearização por Lyapunov e Blanchard–Kahn, e a lista do que foi admitido.
- [ ] O MIC-G05 ainda enuncia o teorema de Nash como "admitido"; agora ele está provado no MAT-M05 — atualizar a frase quando o MIC-G05 for revisado.
- [ ] Pendências anteriores continuam (aplicações com dados reais de micro, macro e estatística; revisões; trilha "Base quantitativa"; fonte dos sumários).
- [ ] Próximos capítulos naturais: o doutorado de Matemática (MAT-D01 *Cálculo das variações e controle ótimo*, MAT-D02 *Programação dinâmica determinística*, que agora tem o MAT-M07 e o MAT-M04), ou os capítulos de mestrado de Micro (MIC-M02 a MIC-M06), cujas ferramentas matemáticas estão todas escritas.

## 26/12/2026 — EST-D01 a EST-D04 (doutorado de Probabilidade e Estatística)

**Feito** (quatro capítulos, status rascunho; leituras padrão mais referências novas: Norris, Levin–Peres, Meyn–Tweedie, Hamilton (1989), Diaconis–Freedman, Brockwell–Davis, White (2001), Hodrick–Prescott, Hall–Heyde, McLeish, Lo–MacKinlay, Hall (1978), Karatzas–Shreve, Mörters–Peres, Achdou et al.). Com eles, a Parte 2 está inteira escrita (16 de 16 capítulos).

- **EST-D01** *Cadeias de Markov*:
  - Chapman–Kolmogorov, propriedade de Markov, representação por choques uniformes; comunicação, recorrência (critério por funções geradoras), passeio em $\Z$ sem Stirling, cadeias finitas com cota geométrica;
  - tempos de parada e Markov forte; visitas e excursões iid; medida invariante de um ciclo, unicidade, recorrência positiva $\iff$ distribuição estacionária, fórmula de Kac; balanço detalhado e reversibilidade;
  - teorema ergódico por regeneração (paga a admissão do EST-M06); período, acoplamento de Doeblin, condição de Doeblin com taxa $(1-\delta)^{\lfloor n/m\rfloor}$, papel de $\abs{\lambda_2}$;
  - núcleos, AR(1) gaussiano, funções aleatórias contrativas em média (iteração para trás, com prova), caudas de Kesten; filtro de Hamilton.
  - Aplicação: modelo de Hamilton com dois regimes para o PIB (SGS 22109), estimado até 2019 e aplicado à amostra inteira; episódios de recessão gerados dos dados. Interativos: convergência numa cadeia de três estados do ciclo (com o caso periódico) e iteração para frente × para trás.
- **EST-D02** *Processos estacionários, ergodicidade e representação de Wold*:
  - estacionariedade forte e fraca, autocovariâncias positivas semidefinidas; lei em média quadrática (com a recíproca) e variância de longo prazo;
  - transformações que preservam medida, lema maximal de Garsia e teorema de Birkhoff (q.c. e $L^1$, com identificação do limite); sequências iid são ergódicas; mistura;
  - filtros lineares, AR($p$) causal (fatoração e cota geométrica), Yule–Walker, ARMA e invertibilidade; teorema de Wold com prova completa no espaço de Hilbert (operador de deslocamento unitário); previsão;
  - densidade espectral (Fejér, inversão), filtros no domínio da frequência, ganho do filtro HP.
  - Aplicação: sazonalidade, persistência (AR por BIC na série dessazonalizada), coeficientes de Wold e erro padrão da inflação média pela variância de longo prazo (IPCA 433, desde 2004). Interativos: explorador ARMA(2,1) com triângulo, autocorrelações, Wold e espectro; médias temporais ergódicas × não ergódicas.
- **EST-D03** *Martingais*:
  - filtrações e tempos de parada; decomposição de Doob; transformadas de martingal; parada opcional (limitada e com as três condições), identidades de Wald, ruína do jogador;
  - desigualdades maximal e $L^p$ de Doob; lema dos cruzamentos e convergência; integrabilidade uniforme (quatro equivalências), martingal de Lévy, leis 0–1 de Lévy e de Kolmogorov; Azuma–Hoeffding;
  - TCL de McLeish para arranjos de diferenças de martingal (prova completa, com a expansão $e^{ix} = (1+ix)e^{-x^2/2 + r(x)}$) e corolário de Billingsley–Ibragimov.
  - Aplicação: o câmbio é um martingal? Autocorrelações com bandas robustas, razões de variância de Lo–MacKinlay e aglomeração de volatilidade (PTAX diária, SGS 1, desde jul/1999). Interativos: ruína do jogador e urna de Pólya.
- **EST-D04** *Movimento browniano e cálculo de Itô*:
  - caracterização gaussiana, construção de Lévy (com prova), escala e martingais; variação quadrática, variação total infinita, não diferenciabilidade em ponto fixo, princípio da reflexão;
  - integral de Itô (isometria, extensão, continuidade via Doob), $\int B\,\dd B$; lema de Itô para $f(B_t)$ com prova; EDEs com coeficientes lipschitzianos (Picard + Grönwall), Ornstein–Uhlenbeck como AR(1) exato; Feynman–Kac;
  - Girsanov com deriva constante (prova pela função geradora) e fórmula de Black–Scholes.
  - Aplicação: Selic (SGS 432, mensal desde 2004) como processo de Ornstein–Uhlenbeck: reversão, meia-vida, leque de três anos e curva de Vasicek com prêmio de risco nulo. Interativos: variação quadrática × total (com Donsker) e arrasto da volatilidade no browniano geométrico.
- Cada capítulo tem laboratório, 7 a 9 exercícios resolvidos e 14 flashcards (56 cartões no total).
- Admitidos: suavizador de Kim; cadeias de Harris (Meyn–Tweedie) e o teorema ergódico em espaço contínuo; TCL para cadeias; Pólya em $d \geq 3$; teoria espectral de matrizes (MAT-M02); Herglotz e representação espectral; mistura de gaussianos com $\gamma \to 0$; teoria assintótica do periodograma; parada opcional geral para martingais UI; aproximação de Gordin; Markov forte do browniano; Donsker; Paley–Wiener–Zygmund; densidade geral dos processos simples; localização e extensões do lema de Itô; Girsanov geral (Novikov); existência no modelo CIR; ordem de Euler–Maruyama.
- Infraestrutura: a série 1 do SGS (PTAX diária) entrou no catálogo do pacote `formacao` como `cambio` e no apêndice de dados.

**Pendências**

- [ ] David conferir no site as quatro aplicações com dados reais, testadas aqui só com dados sintéticos: PIB 22109 (o modelo de Hamilton converge? os episódios fazem sentido diante da cronologia do CODACE?), IPCA 433, câmbio diário (primeira série diária longa — verificar se a CI baixou as janelas de nove anos do SGS sem erro) e Selic 432.
- [ ] David revisar EST-D01 a EST-D04, em especial o nível de detalhe das provas de Birkhoff, Wold, McLeish e da construção de Lévy, e a lista do que foi admitido.
- [ ] Pendências anteriores continuam (aplicações com dados reais de micro, macro e estatística; revisões; trilha "Base quantitativa"; fonte dos sumários).
- [ ] Próximos capítulos naturais: MAT-M02 *Álgebra linear II* (pré-requisito declarado do EST-D01, cuja teoria espectral ficou admitida) ou FIN-D02 *Tempo contínuo: não arbitragem e Black–Scholes–Merton*, que agora tem o cálculo de Itô.

## 17/12/2026 — MAC-G01 Contas nacionais e medidas macroeconômicas

**Feito** (primeiro capítulo da Parte 6, status rascunho; leituras padrão: Blanchard e Mankiw, mais as notas metodológicas do IBGE, o SNA 2008 e o BPM6)

- Teoria:
  - PIB por valor adicionado; tabela de insumo-produto com importações e prova de que as óticas da produção, da renda e da despesa coincidem (somando linhas e colunas); preços básicos × de mercado; RNB e RNDB; limites do PIB;
  - índices de volume e de preços de Laspeyres, Paasche e Fisher, com a decomposição $V_t/V_{t-1} = Q^LP^P = Q^PP^L = Q^FP^F$ (o deflator de um PIB em Laspeyres é um Paasche de preços); encadeamento e não aditividade; contribuições para o crescimento (prova de que somam o crescimento); taxas trimestrais e carregamento estatístico;
  - IPCA, INPC e IGPs; IPCA × deflator; acumulação de taxas (produto ≥ soma, por indução), anualização, 12 meses × dezembro a dezembro × média anual;
  - conceitos da PNAD Contínua, identidade nível da ocupação = participação × (1 − u), desalento e subutilização; modelo de fluxos com $u^* = s/(s+f)$, convergência e meia-vida;
  - balanço de pagamentos (BPM6), $\mathrm{TC} + \mathrm{CK} = \mathrm{CF}$, $S - I = \mathrm{TC}$ e déficits gêmeos como identidade; como o IBGE organiza o SCN anual e as Contas Nacionais Trimestrais.
- Aplicação: PIB brasileiro pela ótica da despesa e da produção (SIDRA 1846), contribuições anuais para o crescimento (SIDRA 5932, taxa acumulada no ano do 4º trimestre), deflator × média anual do IPCA, e taxa de desocupação (SGS 24369). Os resumos em texto saem dos dados.
- Interativos: índices de volume e de preços com dois bens; dinâmica do desemprego no modelo de fluxos.
- Laboratório (tabela de insumo-produto, índices e contribuições, carregamento, acumulação de taxas, fluxos, poupança–investimento), 9 exercícios resolvidos, 14 flashcards.
- Tabelas 1846 e 5932 do SIDRA documentadas no apêndice de dados (códigos conferidos nos metadados da API do IBGE).
- A Parte 6 entra no PDF pela primeira vez.

**Pendências**

- [ ] David conferir no site a aplicação com dados reais (SIDRA 1846 e 5932, IPCA 433, desocupação 24369), testada aqui só com dados sintéticos — em especial o sinal das importações na tabela 1846 (o código usa o valor absoluto e subtrai) e a coluna "estoques e resíduo" das contribuições.
- [ ] Pendências das sessões anteriores continuam (aplicações com dados reais de micro e estatística, revisões).
- [ ] Próximos capítulos naturais na macro: MAC-G02 *Crescimento de longo prazo: fatos e o modelo de Solow* (já tem MAT-G08) ou MAC-G04 *Moeda, inflação e bancos centrais*.

## 15/12/2026 — MIC-G01 a MIC-G05 e MIC-M01 (microeconomia até a teoria do consumidor)

**Feito** (seis capítulos, status rascunho; leituras padrão: Varian, Osborne–Rubinstein, MWG e Jehle–Reny)

- **MIC-G01** *Escolha do consumidor e demanda*:
  - preferências, monotonicidade, não saciedade local, convexidade $\iff$ quase-concavidade; TMS como inclinação da curva de indiferença; cinco famílias (Cobb–Douglas, substitutos, Leontief, quase-linear, CES);
  - demanda: existência, homogeneidade, lei de Walras, unicidade; condições de otimalidade com cantos (necessárias por direções viáveis, suficientes com quase-concavidade, via lema do gradiente);
  - elasticidades e agregações de Engel e Cournot; decomposição de Slutsky, lei da demanda compensada (preferência revelada), equação de Slutsky, Giffen $\Rightarrow$ inferior; excedente do consumidor exato sob quase-linearidade.
  - Aplicação: preço relativo dos alimentos no IPCA (SIDRA 7060) e uma família Cobb–Douglas hipotética (compensação de Slutsky × hicksiana). Interativo: escolha ótima e decomposição de Slutsky para quatro preferências.
- **MIC-G02** *Produção, custos e a firma*:
  - tecnologias homogêneas (Euler), elasticidade de substituição; minimização de custos (Lagrange e suficiência com quase-concavidade); propriedades da função custo, Shephard, simetria das demandas condicionadas; custo de tecnologia homogênea;
  - CMe × CMg; oferta de curto prazo e decisão de fechar; função lucro, Hotelling, lei da oferta; envoltória curto/longo prazo e Le Chatelier; entrada livre e oferta horizontal.
  - Aplicação ilustrativa: choque de demanda no curto e no longo prazo. Interativo: custos de curto e longo prazo com tangência e elasticidades de oferta.
- **MIC-G03** *Mercados competitivos e bem-estar*:
  - equilíbrio parcial (existência, unicidade, estática comparativa); o equilíbrio maximiza o excedente total; incidência e peso morto (fórmula integral exata, triângulo de Harberger);
  - caixa de Edgeworth, TMS iguais, lei de Walras, equilíbrio Cobb–Douglas; primeiro e segundo teoremas do bem-estar (versão diferenciável 2×2);
  - externalidades e Pigou; Coase em versão quase-linear (com prova); Samuelson e carona.
  - Aplicação ilustrativa: incidência e peso morto por elasticidades. Interativos: incidência e caixa de Edgeworth.
- **MIC-G04** *Escolha intertemporal*:
  - restrição intertemporal e equação de Fisher; Euler (com cantos excluídos por Inada), perfil do consumo, CRRA e EIS; credores e devedores (preferência revelada); poupança × juros com CRRA;
  - Fisher e o teorema da separação; VPL × TIR (unicidade em projetos convencionais, TIR múltipla, ordenação errada); suavização e renda permanente.
  - Aplicação: juro real ex post (meta Selic 432 e IPCA 433) e crescimento do consumo implícito pela equação de Euler. Interativo: consumidor de dois períodos CRRA.
- **MIC-G05** *Introdução à teoria dos jogos*:
  - forma normal, dominância, Nash; eliminação iterada (equilíbrios sobrevivem; sobrevivente único é o único equilíbrio); mistas e princípio da indiferença; teorema de Nash admitido;
  - forma extensiva, EPS e indução retroativa (Kuhn, com prova por indução na profundidade); Cournot com $n$ firmas, Bertrand (com prova), Stackelberg; Lerner = $s_i/|\varepsilon|$ e HHI.
  - Aplicação ilustrativa: fusões no Cournot (paradoxo das fusões e eficiência exigida = margem pré-fusão). Interativos: melhores respostas em cinco jogos 2 × 2 e Cournot com $n$ firmas.
- **MIC-M01** *Teoria do consumidor*:
  - representáveis são racionais; lexicográfica sem representação (injeção em $\Q$); teorema de representação contínua (com monotonicidade, via conexidade);
  - continuidade de $v$ e da demanda (Berge para o PMU, com prova); propriedades de $v$; AFrPR;
  - função dispêndio e demanda hicksiana; dualidade (com prova); Shephard e Roy; Slutsky, matriz simétrica, NSD e $Sp = 0$; integrabilidade (enunciada);
  - VC, VE e excedente (ordem para bens normais); Konüs; índice exato CES como média de potência e viés entre geométrico e Laspeyres (Jensen); Gorman (com prova da necessidade), consumidor representativo, SMD (enunciado).
  - Aplicação: viés de substituição entre os nove grupos do IPCA (Laspeyres × CES × geométrico). Interativo: VC, VE e excedente com CES.
- Cada capítulo tem laboratório, 7 a 8 exercícios resolvidos e 12 a 14 flashcards (75 cartões no total).
- Admitidos: teorema de Nash (prova em MIC-M05/MAT-M05); representação contínua sem monotonicidade (Debreu); diferenciabilidade de $e$ quando $h$ é única; integrabilidade (Hurwicz–Uzawa); Sonnenschein–Mantel–Debreu.
- Infraestrutura: `sympy` entrou em `requirements.txt` (laboratórios simbólicos de MIC-G01 e MIC-G02); primeira tabela do SIDRA no livro (7060), documentada no apêndice de dados; apêndice A ganhou o alfabeto grego (sessão anterior) e a notação de ortantes e desigualdades entre vetores.
- CI: a publicação falhou duas vezes porque a consulta anônima do Quarto à última versão do TinyTeX recebeu 403 da API do GitHub; o passo de instalação passou a usar o `GITHUB_TOKEN` do workflow, e a execução seguinte publicou normalmente.

**Pendências**

- [ ] David conferir no site as três aplicações com dados reais: MIC-G01 e MIC-M01 usam a tabela 7060 do SIDRA (primeira vez que a CI baixa do SIDRA — verificar se a API respondeu ao runner do GitHub); MIC-G04 usa Selic 432 e IPCA 433. Testadas aqui só com dados sintéticos.
- [ ] David revisar os seis capítulos de micro; em particular, decidir se a graduação deve trazer KKT formal (hoje as condições de canto são provadas por direções viáveis) e se a aplicação de MIC-G03 e MIC-G05 deveria ter dados reais.
- [ ] Pendências anteriores continuam (revisão de EST-G/EST-M, MAT-M01, MAT-M10; aplicações do IPCA em MAT-G03/MAT-G08; trilha "Base quantitativa"; fonte dos sumários).
- [ ] Próximos capítulos naturais: MAT-M04 *Estática comparativa* (pré-requisito de MIC-M01, que provou só o caso necessário de Berge e usou Shephard/Roy sem o envelope geral) e MIC-M02 *Escolha sob incerteza*.

## 26/11/2026 — EST-M01 a EST-M06 (mestrado de Probabilidade e Estatística)

**Feito** (seis capítulos, status rascunho; leituras padrão mais sete referências novas: Williams, van der Vaart, Lehmann–Casella, Lehmann–Romano, Robert, Benjamini–Hochberg e White)

- **EST-M01** *Probabilidade com teoria da medida*:
  - $\sigma$-álgebras, geradores de Borel, conjunto de Vitali; teorema $\pi$-$\lambda$ e unicidade (a função de distribuição determina a lei);
  - extensão de Carathéodory, comprimento enumeravelmente aditivo (Heine–Borel), medida de Lebesgue, Lebesgue–Stieltjes pelo quantil;
  - funções mensuráveis, aproximação por simples, lema de Doob–Dynkin; integral de Lebesgue, TCM, Fatou, TCD, derivação sob a integral, Riemann como caso particular;
  - mudança de variáveis (LOTUS geral), densidades em relação a qualquer medida (mistas), medida produto, Tonelli–Fubini (com contraexemplo), mudança de variáveis linear em $\R^n$ (densidade da normal multivariada);
  - dígitos binários iid e existência de sequências independentes; Radon–Nikodym (enunciado), regra da cadeia, distribuição de Cantor, mudança de medida.
  - Aplicação: variações da meta Selic (SGS 432) como distribuição discreta, contra o IPCA. Interativos: Riemann × Lebesgue (com a escada de Cantor) e quatro sequências que testam TCM/TCD.
- **EST-M02** *Esperança condicional*:
  - $L^p$, Hölder, Minkowski, inclusões, Riesz–Fischer; esperança condicional como projeção em $L^2$ e extensão a $L^1$;
  - propriedades (torre, retirar o conhecido, TCM/TCD condicionais), Jensen condicional, decomposição da variância e valor da informação;
  - paradoxo de Borel–Kolmogorov; representação de Riesz e prova de Radon–Nikodym (von Neumann); fórmula de Bayes abstrata;
  - distribuições condicionais regulares (existência para variáveis reais, desintegração); independência condicional.
  - Aplicação: previsão do IPCA com conjuntos de informação aninhados (sazonalidade, 1 e 3 defasagens), dentro e fora da amostra. Interativos: esperança condicional em partições com a torre e o paradoxo de Borel–Kolmogorov por simulação.
- **EST-M03** *Modos de convergência e teoremas-limite*:
  - relações entre os modos e contraexemplos (máquina de escrever, pulso); Borel–Cantelli I e II; lei forte de Etemadi (com divergência sem média);
  - Skorokhod em $\R$, Portmanteau, mapeamento contínuo, Slutsky; integrabilidade uniforme;
  - funções características, resto de Taylor complexo, inversão, unicidade (e unicidade da FGM por analiticidade), Helly, tensão, continuidade de Lévy (e versão pela FGM);
  - Lindeberg–Feller, Lindeberg–Lévy, Lyapunov, Cramér–Wold, TCL multivariado, $O_p$/$o_p$, método delta multivariado, Glivenko–Cantelli e DKW.
  - Aplicação: função de distribuição empírica do IPCA com banda de DKW e comparação 2000–2012 × 2013+. Interativos: máquina de escrever e Glivenko–Cantelli com banda.
- **EST-M04** *Suficiência, verossimilhança e eficiência*:
  - suficiência e fatoração (caso discreto provado), suficiência mínima, famílias exponenciais (momentos por $A$, EMV como igualação de momentos), completude via unicidade da FGM, Basu;
  - Rao–Blackwell, Lehmann–Scheffé, Cramér–Rao multivariado;
  - consistência de Wald (desigualdade da informação), normalidade assintótica do EMV, Hodges, EMV sob má especificação e sanduíche.
  - Aplicação: normal × $t$ por EMV para o crescimento do IBC-Br (SGS 24364), erros padrão pela informação × sanduíche. Interativos: Rao–Blackwell para $e^{-\lambda}$ e superefficiência de Hodges.
- **EST-M05** *Testes ótimos e regiões de confiança*:
  - Neyman–Pearson completo (aleatorizado: existência, suficiência, necessidade); RVM e Karlin–Rubin; ausência de UMP bilateral; testes não viesados;
  - trindade (RV, Wald, escore), Wilks com nula simples e composta (complemento de Schur), poder local, não invariância de Wald;
  - regiões por inversão, verossimilhança perfilada, limites UMA; Holm e Benjamini–Hochberg (com provas).
  - Aplicação: persistência das quedas do PIB como cadeia de Markov, trindade e região de confiança por RV. Interativos: Neyman–Pearson binomial com curva ROC e geometria da trindade.
- **EST-M06** *Inferência bayesiana*:
  - teorema de Bayes para densidades (como distribuição condicional regular); conjugadas (beta–binomial, normal–normal, famílias exponenciais), preditiva;
  - estimadores de Bayes por perda (média, mediana, quantil, moda), viés, admissibilidade, minimax; HPD; Jeffreys e invariância; prioris impróprias;
  - fator de Bayes, paradoxo de Lindley, BIC; Bernstein–von Mises (admitido); James–Stein com lema de Stein; Metropolis–Hastings e Gibbs (balanço detalhado).
  - Aplicação: AR(1) bayesiano do IPCA por Gibbs (persistência, meia-vida, média de longo prazo). Interativos: atualização beta–binomial e Metropolis numa bimodal.
- Cada capítulo tem laboratório, 7 a 8 exercícios resolvidos e 14 ou 15 flashcards (85 cartões no total).
- Resultados admitidos na graduação e agora demonstrados: unicidade da FGM, continuidade de Lévy, Slutsky, LOTUS geral, Tonelli, derivação sob a integral, lei de Khinchin (via lei forte), mudança de variáveis linear, normalidade assintótica do EMV, Wilks.
- Admitidos nos capítulos de mestrado: extensão de Kolmogorov; mudança de variáveis não linear em $\R^n$; diferenciação e decomposição de Lebesgue; densidade das contínuas em $L^p$; integral de Dirichlet e princípio da identidade (análise complexa); Skorokhod em $\R^k$; recíproca de Feller; DKW–Massart; fatoração geral (Halmos–Savage); convolução de Hájek–Le Cam; UMPNV em famílias exponenciais e teste $t$; terceiro lema de Le Cam; Benjamini–Yekutieli; Bernstein–von Mises; aproximação de Laplace/BIC; teorema ergódico para cadeias de Markov; classe completa de Wald.
- Dados novos usados: meta Selic (432) e IBC-Br dessazonalizado (24364), já no catálogo do pacote `formacao`.

**Pendências**

- [ ] David conferir no site as seis aplicações com dados reais (Selic 432, IPCA 433, IBC-Br 24364, PIB 22109), testadas aqui só com séries sintéticas.
- [ ] David revisar EST-M01 a EST-M06, em especial o nível de detalhe das provas de Carathéodory, Etemadi, Lévy e Wilks composto, e a escolha do que foi admitido.
- [ ] Trilha "Base quantitativa": inclui EST-M02 e EST-M03, mas não EST-M01, de que ambos dependem (e não inclui EST-G04); decidir se acrescenta.
- [ ] Pendências anteriores continuam: revisar EST-G01 a G06, MAT-M01 e MAT-M10; conferir as aplicações do IPCA do MAT-G03 e MAT-G08; informar a fonte dos sumários.
- [ ] Próximos capítulos naturais: ECM-G02 *Regressão linear múltipla* (abre a econometria) ou EST-D01 *Cadeias de Markov* (paga o teorema ergódico admitido aqui).

## 26/11/2026 — EST-G01 a EST-G06 (graduação de Probabilidade e Estatística)

**Feito** (seis capítulos, status rascunho, com referências padrão: DeGroot & Schervish, Casella & Berger e Bussab & Morettin)

- **EST-G01** *Probabilidade: axiomas, condicionamento e Bayes*:
  - axiomas de Kolmogorov e consequências, inclusão–exclusão por indução, continuidade da probabilidade;
  - contagem (Mega-Sena, aniversários, encontros $\to 1/e$), probabilidade condicional, regra do produto, probabilidade total;
  - Bayes e forma de razão de chances (sinal de recessão), independência dois a dois × mútua, independência condicional, ensaios repetidos;
  - aplicação: persistência das quedas do PIB (série 22109). Interativos: grade de frequências de Bayes e problema do aniversário.
- **EST-G02** *Variáveis aleatórias e distribuições*:
  - propriedades da função de distribuição, casos discreto, contínuo e misto, função quantil e VaR;
  - Bernoulli, binomial, geométrica (falta de memória), Poisson como limite da binomial, hipergeométrica;
  - uniforme, exponencial, normal, gama ($\Gamma(1/2) = \sqrt\pi$), log-normal, Pareto; teorema da transformação e transformada integral de probabilidade;
  - aplicação: distribuição da inflação mensal (IPCA, série 433) e contagens anuais pela binomial. Interativos: binomial × Poisson e método da inversa.
- **EST-G03** *Esperança, momentos e distribuições conjuntas*:
  - esperança, LOTUS, fórmula da cauda, momentos, FGM, Jensen (equivalente certo);
  - conjuntas, marginais e condicionais; covariância, variância da soma, correlação em $[-1, 1]$, diversificação;
  - esperança condicional, esperanças iteradas, variância total, melhor preditor; normal multivariada por combinações lineares e condicional normal;
  - aplicação: pares consecutivos do IPCA, esperança condicional por faixas contra a melhor previsão linear. Interativos: normal bivariada e Jensen.
- **EST-G04** *Amostragem e teoremas-limite*:
  - Markov, Chebyshev, LGN fraca, continuidade em probabilidade, consistência da variância amostral;
  - TCL demonstrado pela FGM, de Moivre–Laplace, Slutsky, estatística $t$ assintótica, método delta (lema de Carathéodory);
  - $\chi^2$, $t$ (densidade derivada) e $F$; teorema das amostras normais;
  - aplicação: reamostragem do IPCA para ver o TCL agir numa população assimétrica. Interativos: LGN (inclusive Pareto $\alpha = 1{,}5$ e Cauchy) e TCL.
- **EST-G05** *Estimação pontual e intervalar*:
  - viés, EQM, consistência; escore, informação de Fisher, Cramér–Rao demonstrado;
  - momentos e máxima verossimilhança (exemplos, invariância, normalidade assintótica);
  - intervalos: normal exato, Wald, Wilson, diferença de médias, baseado no EMV;
  - aplicação: inflação média em 2004–2008, 2010–2014 e 2017–2019, com erro padrão corrigido por AR(1). Interativos: cobertura de intervalos e verossimilhança.
- **EST-G06** *Testes de hipóteses*:
  - erros, tamanho, poder do teste $z$ e tamanho amostral; valor-p uniforme sob $H_0$ e más interpretações;
  - Neyman–Pearson demonstrado, teste UMP unilateral, razão de verossimilhança e Wilks (mencionado);
  - médias, proporções, variância combinada, Welch, pareado; dualidade testes–intervalos; testes múltiplos e Bonferroni;
  - aplicação: IPCA de 2017–2018 contra a meta de 4,5% e comparação entre períodos. Interativos: poder e histograma de valores-p.
- Cada capítulo tem laboratório, 8 exercícios resolvidos e 13–14 flashcards (81 cartões no total).
- Resultados admitidos (enunciados, com referência): unicidade da FGM (escalar e vetorial), continuidade de Lévy via FGM, Slutsky, LOTUS geral, troca de integrais (Tonelli), derivação sob o sinal de integral, LGN de Khinchin, mudança de variáveis multivariada (densidade da normal), normalidade assintótica do EMV, Wilks. Todos voltam com prova nos EST-M01 a EST-M05.
- As aplicações foram testadas na sandbox com séries sintéticas no formato do SGS (a API do BCB não é acessível daqui); os resumos em texto são gerados a partir dos dados, sem números fixos no texto.

**Pendências**

- [ ] David conferir no site as seis aplicações com dados reais (PIB 22109 e IPCA 433), em especial as frases geradas a partir dos dados.
- [ ] David revisar EST-G01 a EST-G06 (nível das provas, escolha dos resultados admitidos).
- [ ] Pendências anteriores continuam: revisar MAT-M01 e MAT-M10; conferir as aplicações do IPCA do MAT-G03 e MAT-G08; informar a fonte dos sumários.
- [ ] Próximos capítulos naturais: ECM-G02 *Regressão linear múltipla*, que agora tem toda a base de graduação, ou EST-M01 *Probabilidade com teoria da medida*, que paga as admissões acima.

## 24/11/2026 — MAT-M01 e MAT-M10

**Feito** (dois capítulos, status rascunho, com referências padrão e duas novas: Lima, *Espaços Métricos*, e Kreyszig)

- **MAT-M01** *Análise real em $\R^n$ e espaços métricos*:
  - métricas ($d_1$, $d_2$, $d_\infty$, discreta, supremo em $B(S)$, $d_1$ em $C[a, b]$); abertos, fechados, interior, fecho e fronteira;
  - topologia relativa, métricas equivalentes e uniformemente equivalentes, produtos; fecho por sequências;
  - completude: $\R^n$ e $B(S)$ completos, teorema da interseção de Cantor, completamento pelo mergulho de Kuratowski (com unicidade);
  - continuidade (quatro caracterizações), continuidade uniforme, Lipschitz, homeomorfismos (completude não é topológica), extensão de funções uniformemente contínuas;
  - compacidade: três caracterizações métricas (com número de Lebesgue), celas encaixadas, celas compactas por bisseção, Heine–Borel, Bolzano–Weierstrass, Heine–Cantor;
  - Weierstrass, existência da demanda, funções coercivas; conexidade, intervalos, valor intermediário, caminhos.
  - Interativos: bolas em quatro métricas (com a métrica ferroviária) e bisseção de Bolzano–Weierstrass.
- **MAT-M10** *Espaços normados e com produto interno*:
  - normas; Young, Hölder e Minkowski; produtos internos, Cauchy–Schwarz, lei do paralelogramo;
  - Banach $\iff$ séries absolutamente convergentes convergem; $\ell^p$ completo; exemplos incompletos ($c_{00}$, $C[0,1]$ com $\norm\cdot_1$, polinômios);
  - equivalência das normas em dimensão finita; lema de Riesz e bola compacta só em dimensão finita;
  - operadores limitados, norma de operador, $\mathcal L(X, Y)$ de Banach, derivação ilimitada; série de Neumann (generaliza Leontief);
  - aplicação: preço de um ativo numa cadeia de Markov com investidor neutro ao risco (números ilustrativos);
  - teorema da projeção (convexos completos), projeção sobre subespaços, complemento ortogonal, Gram–Schmidt, MQO como projeção, HJ como exercício.
  - Interativos: bolas de $\norm\cdot_p$ (inclusive $p < 1$) e projeção de funções sobre polinômios de Legendre.
- Cada capítulo tem laboratório, 9 exercícios resolvidos e 16 flashcards.
- Estrutura: macros `\inner`, `\diam`, `\interior`; MAT-M10 entra na trilha "Base quantitativa" (depois de MAT-M01) e vira pré-requisito de MAT-M08, que pode citar o teorema da projeção em vez de reprová-lo.
- Divisão de trabalho com MAT-M07: a completude de $B(S)$ ficou no MAT-M01; o MAT-M07 fica com $C_b$ fechado em $B(S)$, Dini, Arzelà–Ascoli e Bellman.
- Admissão nova: recíproca da lei do paralelogramo (Jordan–von Neumann), apenas mencionada.

**Pendências**

- [ ] David revisar MAT-M01 e MAT-M10, em especial o nível de detalhe das provas de compacidade.
- [ ] Pendências anteriores continuam: conferir a aplicação do IPCA do MAT-G08; informar a fonte dos sumários.
- [ ] Próximos capítulos naturais: MAT-M02 *Álgebra linear II* (critério de Sylvester, SVD) e MAT-M08 *Conjuntos convexos e separação*.

## 24/11/2026 — MAT-G04 a MAT-G08

**Feito** (cinco capítulos, status rascunho, com referências padrão: Lima, Rudin, Simon & Blume, Sydsæter, Strang, Sundaram)

- **MAT-G04** *Integração e aplicações*:
  - Darboux, integrabilidade de funções monótonas e contínuas (continuidade uniforme), propriedades e TFC;
  - logaritmo como integral e exponencial, cumprindo o que o MAT-G03 admitiu; substituição e partes;
  - integrais impróprias, teste da integral, constante de Euler–Mascheroni e função gama;
  - regra de Leibniz com limites variáveis e integral gaussiana;
  - excedentes e peso morto, valor presente contínuo e duration;
  - aplicação com curva de Lorenz e Gini calibrados ao Gini do IBGE (PNAD 2023).
- **MAT-G05** *Álgebra linear I*:
  - Cauchy–Schwarz e correlação; matrizes como transformações lineares;
  - eliminação de Gauss–Jordan, existência e unicidade, lema da troca, dimensão, posto linha = posto coluna, núcleo e imagem;
  - sete caracterizações da inversa; determinante pela fórmula de Leibniz, Laplace, Cramer;
  - Leontief com série de Neumann (matriz ilustrativa de três setores); mercados completos.
- **MAT-G06** *Cálculo em várias variáveis*:
  - derivada como aplicação linear e galeria de contraexemplos; $C^1$ implica diferenciável;
  - regra da cadeia, contabilidade do crescimento, valor médio e desigualdade do valor médio;
  - gradiente e TMS; Schwarz (e contraexemplo); Taylor de segunda ordem; Euler e esgotamento do produto;
  - Fubini no retângulo, demonstrado pela regra de Leibniz; mudança de variáveis admitida.
- **MAT-G07** *Otimização*:
  - CPO, formas quadráticas ($2 \times 2$ demonstrado; Sylvester admitido) e CSO;
  - concavidade e ótimos globais; MQO como otimização;
  - função implícita no plano (demonstrada), Lagrange ($n = 2$ demonstrado, geral enunciado), qualificação (cúspide);
  - multiplicador como preço sombra; hessiana orlada ($n = 2$ demonstrado);
  - consumidor, firma, carteira de variância mínima.
- **MAT-G08** *Equações em diferenças e diferenciais*:
  - primeira ordem, teia de aranha, solução para frente e bolhas; complexos e De Moivre (trigonometria admitida);
  - segunda ordem e triângulo de estabilidade (demonstrado); Samuelson;
  - EDOs de primeira e segunda ordem; sistemas $2 \times 2$ com autovalores; linearização; Solow;
  - aplicação: AR(1) da inflação mensal (IPCA, SGS 433, desde 2000).
- Cada capítulo tem 2 interativos, laboratório, 7 a 9 exercícios resolvidos e cerca de 14 flashcards.
- Admissões explícitas, para cumprir depois: funções trigonométricas; critério de Sylvester (MAT-M02); teorema de Lagrange geral e função implícita em $\R^n$ (MAT-M04); mudança de variáveis em integrais duplas (EST-M01); Picard–Lindelöf (MAT-M06).

**Pendências**

- [ ] David conferir, no site, os números da aplicação do IPCA do MAT-G08 (testada só com dados simulados).
- [ ] Saber de que livro ou notas são os sumários enviados, para incluí-los nas leituras.
- [ ] Próximos capítulos naturais: MAT-M01 *Análise real em $\R^n$ e espaços métricos* e MAT-M02 *Álgebra linear II* (que demonstra o critério de Sylvester).

## 24/11/2026 — Currículo confrontado com o sumário de um livro de análise para economistas

**Feito**

- Segundo sumário enviado por David (26 capítulos, de lógica a pontos fixos): 97 de 140 itens já cobertos, 16 parciais, 27 ausentes; a lacuna principal era a análise convexa.
- Novos capítulos planejados:
  - **MAT-M10** *Espaços normados e com produto interno* (entre MAT-M01 e MAT-M07; traz Banach e Hilbert para o mestrado);
  - **MAT-M08** *Conjuntos convexos e separação* (com Farkas e Gordan);
  - **MAT-M09** *Funções convexas e subdiferencial* (com Jensen).
- MAT-M03 passa a se chamar *Otimização com restrições de desigualdade e dualidade* (Fritz John, KKT, Slater, ponto de sela, dualidade, sensibilidade) e depende de MAT-M09. O nome do arquivo foi mantido, para não quebrar links.
- Tópicos acrescentados: MAT-M01 (topologia relativa, métricas equivalentes, completamento, Lipschitz, homeomorfismos, extensão de uniformemente contínuas), MAT-M07 (Dini, aproximação de Weierstrass, séries de potências), MAT-G06 (derivada como aplicação linear, direcionais, contraexemplos, $C^1$, desigualdade do valor médio, conjuntos de nível, Schwarz), MAT-G07 (qualificação de restrições), MAT-M04 (conjuntos de nível e espaço tangente), MAT-M05 (Sperner, Schauder), MAT-D04 (reorientado para $L^p$, duais e Riesz), EST-G03 (Jensen).
- Trilha "Base quantitativa": MAT-M08 e MAT-M09 antes de MAT-M03.
- Seções novas nos capítulos escritos:
  - MAT-G02: reta estendida; limites superior e inferior na reta estendida; equivalências da completude (cinco formas, com demonstração); rearranjos (Dirichlet e Riemann); séries de potências e raio de convergência; laboratório do rearranjo; 2 exercícios e 4 flashcards.
  - MAT-G03: descontinuidades de funções monótonas; valor médio de Cauchy e regra de L'Hôpital (0/0 e ∞/∞), com a utilidade CRRA convergindo para o logaritmo; laboratório; 2 exercícios e 2 flashcards.
- `gerar_estrutura.py`: esboços de capítulos planejados sem texto próprio passam a ser regenerados por inteiro (título e roteiro acompanham o currículo).
- Referências novas: Rockafellar (1970), Boyd e Vandenberghe (2004), Luenberger (1969).

## 24/11/2026 — Currículo confrontado com um sumário de Análise

**Feito**

- David enviou o sumário de um curso de Análise (pré-requisitos, $\R$ e $\R^n$, sequências, continuidade, diferenciação, sequências de funções) para conferir a cobertura do currículo: 19 de 26 itens já cobertos, 4 parciais, 3 ausentes.
- Novo capítulo **MAT-M07** *Sequências de funções: convergência uniforme e equicontinuidade* (planejado), entre MAT-M01 e MAT-M05; passa a ser pré-requisito de MAT-D02 (o operador de Bellman precisa da completude das funções limitadas com a norma do supremo) e de MAT-D04.
- Tópicos acrescentados: MAT-M01 (produto interno, normas e Cauchy–Schwarz; celas encaixadas, Bolzano–Weierstrass e Heine–Borel em $\R^n$), MAT-G06 (Taylor em várias variáveis), MAT-M04 (teorema da função inversa).
- MAT-G02: teorema dos intervalos encaixados, com demonstração, contraexemplos, flashcard e linha na ficha-resumo.

**Pendências**

- [ ] Saber de que livro ou notas é o sumário, para incluí-lo nas leituras.

## 22/11/2026 — MAT-G02 e MAT-G03

**Feito**

- Capítulo **MAT-G02** *Números reais, sequências e séries* (status: rascunho), seguindo Lima (*Análise Real*, caps. 2–4) e Rudin (caps. 1 e 3):
  - axioma do supremo, propriedade arquimediana, parte inteira, densidade de $\Q$, existência de $\sqrt 2$;
  - limites de sequências, sequências monótonas (número $e$ com as sequências $(1+1/n)^n$ e $(1+1/n)^{n+1}$), recursão linear e estado estacionário;
  - subsequências, Bolzano–Weierstrass, limites superior e inferior, critério de Cauchy, sequências contrativas e ponto fixo de contrações em $\R$ (ponte para Banach/Bellman);
  - séries (geométrica, harmônica, $\sum 1/n^p$, comparação, absoluta, razão, Leibniz);
  - expansões decimais, cumprindo a promessa do MAT-G01 (unicidade exceto $\ldots 999 = \ldots 000$);
  - valor presente: perpetuidade, Gordon e fluxos limitados;
  - 3 interativos (definição ε–N, iteração linear, somas parciais), laboratório, 9 exercícios, 14 flashcards.
- Capítulo **MAT-G03** *Funções de uma variável: limites, continuidade e derivadas* (status: rascunho), seguindo Lima (caps. 6–9), Simon & Blume e Sydsæter:
  - limites ε–δ e caracterização por sequências; continuidade; exponencial e logaritmo admitidos (construção prometida para o MAT-G04, onde o tópico foi acrescentado);
  - valor intermediário, ponto fixo em dimensão 1, existência de preço de equilíbrio, continuidade da inversa, Weierstrass;
  - derivada pela formulação de Carathéodory (regras do produto, quociente, cadeia e inversa), capitalização contínua;
  - Fermat (promessa do MAT-G01), Rolle, valor médio, cotas para $\log(1+x)$;
  - Taylor com resto de Lagrange, $e^x$ e $\log 2$ como séries (promessas do MAT-G02), condição de segunda ordem;
  - concavidade (quatro caracterizações), máximo global, elasticidade, receita e regra de Lerner;
  - aplicação: IPCA mensal desde 1980 (SGS 433), soma das taxas × inflação acumulada exata;
  - 3 interativos (secante → tangente, polinômios de Taylor, elasticidade e receita), laboratório, 9 exercícios, 14 flashcards.
- Trilha "Base quantitativa": MAT-G02, MAT-G03 e MAT-G04 incluídos entre MAT-G01 e MAT-G05, a pedido de David.

**Pendências**

- [ ] David conferir, no site, os números da aplicação do IPCA (a sandbox não acessa o BCB; o código foi testado com dados simulados).
- [ ] David revisar MAT-G01, MAT-G02 e MAT-G03.
- [ ] Próximo capítulo da trilha: MAT-G04 *Integração e aplicações* (inclui a construção do logaritmo e da exponencial) ou MAT-G05 *Álgebra linear I*.

## 22/11/2026 — MAT-G01 Lógica, conjuntos e métodos de demonstração

**Feito**

- Decisão: a revisão começa pela base quantitativa (trilha "Base quantitativa"), acompanhando o que David está estudando.
- ECM-G01 aprovado por David como padrão de estilo e profundidade.
- Skill `capitulo-formacao-economia` salva: roteiro fixo de cada sessão de estudo.
- Capítulo **MAT-G01** escrito (status: rascunho), com fonte principal em Morais Filho, *Um Convite à Matemática*:
  - lógica proposicional, quantificadores e técnicas de demonstração;
  - conjuntos, relações (equivalência ↔ partição; ordens; preferências racionais e dominância de Pareto) e funções (imagens e pré-imagens, inversa, utilidade ordinal);
  - indução e boa ordenação (soma geométrica e valor presente, Bernoulli, decomposição em primos);
  - cardinalidade (casa dos pombos; $\Z$, $\N\times\N$ e $\Q$ enumeráveis; teorema de Cantor; $\R$ não enumerável);
  - 3 interativos (tabelas-verdade, enumeração de $\N\times\N$, argumento diagonal), laboratório, 9 exercícios resolvidos, 15 flashcards e ficha-resumo.
- Infraestrutura:
  - novo controle `seletor` em `ojs/controles.js`;
  - no PDF, código e saídas quebram linhas longas (fvextra), a numeração ficou sem ponto final e o sumário passou a se chamar "Sumário";
  - `_freeze/` foi para o `.gitignore`;
  - convenção $\N = \{1, 2, \dots\}$ registrada na notação.

**Pendências**

- [ ] David revisar o MAT-G01 e apontar o que faltar em relação ao livro do Daniel Cordeiro.
- [ ] Próximo capítulo da trilha: definir com David (candidatos: MAT-G02 *Números reais, sequências e séries* ou MAT-G05 *Álgebra linear I*).

## 21/11/2026 — Fundação do projeto

**Feito**

- Arquitetura definida: Quarto + GitHub, com três saídas (site, PDF e Anki).
- Currículo de 144 capítulos, da graduação ao doutorado, em 7 partes (`curriculo.yml`), com 5 trilhas de leitura.
- Esqueleto completo do livro:
  - perfis `site`/`pdf`;
  - macros de notação únicas para HTML e PDF;
  - caixas `tcolorbox` sóbrias no PDF e paleta equivalente no site;
  - filtros Lua para o PDF (referências a capítulos não escritos, caixas da ficha e do cabeçalho);
  - pacote `formacao` (dados do BCB/IBGE com cache e estilo gráfico);
  - exportação para o Anki;
  - workflow de publicação no GitHub Pages.
- Apêndices: *Notação e convenções*, *Guia de autoria*, *Fontes de dados brasileiros*.
- Capítulo-piloto **ECM-G01 Regressão linear simples** (status: rascunho):
  - teoria com 4 teoremas, 9 proposições/lemas e demonstrações completas;
  - 2 interativos em OJS (ajuste manual da reta; distribuição amostral de β̂₁);
  - laboratório (MQO do zero vs. `statsmodels`, Monte Carlo, Gauss–Markov na prática);
  - aplicação da lei de Okun com o SGS (24369, 22109);
  - 7 exercícios resolvidos, 11 flashcards, ficha-resumo.
- Verificação: site e PDF renderizados sem avisos; MathJax sem erros; interativos funcionando; o caminho dos dados foi testado com respostas simuladas da API.
- Repositório `medeirosdavid/formacao-economia` criado e enviado; tornado **público** por David, para usar o GitHub Pages gratuito.
- CI: cada *push* gera o site, o PDF e o baralho Anki (artefato **livro** na aba *Actions*) e publica em https://medeirosdavid.github.io/formacao-economia/ quando o repositório é público.
- Interativos passaram a usar controles próprios (`ojs/controles.js`), sem depender de `@observablehq/inputs`.

**Pendências**

- [x] Pages ativado e site publicado (21/11).
- [ ] (Adiado por decisão de David) Ambiente local com Quarto.
- [x] ECM-G01 revisado e aprovado por David (22/11).
- [x] Começar pela base quantitativa (22/11).
