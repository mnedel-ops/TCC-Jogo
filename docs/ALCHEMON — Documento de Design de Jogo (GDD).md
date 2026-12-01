# ALCHEMON — Documento de Design de Jogo (GDD)

**Versão:** atualização de estado do protótipo  
**Referência de código:** repositório `mnedel-ops/TCC-Jogo`, branch `main`, snapshot consultado em 16/11/2026  
**Commit identificado na indexação do repositório:** `ac112fe8094e117201e857bd6a93d7ad74999f22`  
**Engine declarada no GDD existente:** Godot 4.6, renderer GL Compatibility e física Jolt.

## Legenda de status

- **[OK]** Implementado no código consultado.
- **[Parcial]** Implementado com limitações, integração incompleta ou divergência em relação ao design.
- **[Pendente]** Planejado, mas não identificado como implementado.
- **[Extra]** Recurso implementado que não fazia parte do escopo original documentado.

---

## 0. Resumo do estado do protótipo

| Área | Status | Estado observado |
|---|---|---|
| Cenas, portas e spawn | [OK] | `SceneManager`, `SceneDoor` e duas fases de teste. |
| Exploração | [Parcial] | Movimento, interação e câmera funcional; corrida e atalhos F5/F9 não identificados. |
| Encontros | [Parcial] | Encontros por tempo e áreas de colisão; não por passos ou cone de visão. |
| Combate 2×2 por turnos | [OK] | Máquina de fases, iniciativa, comandos, resolução e encerramento. |
| Tipos e efetividade | [OK] | Ciclo Metal > Metaloide > Ametal > Metal; multiplicadores 1,5 / 0,66 / 1,0. |
| Atributos e IV | [Parcial] | Fórmulas de atributos e IV implementados; correspondência química dos atributos-base ainda não consolidada. |
| Personalidades | [Extra] | Modificadores de +10% e −10% em atributos. |
| Temperatura e estados físicos | [Parcial] | Aquecimento do alvo, transições, dano térmico e estados do Composto; a temperatura global da arena não propaga o calor para todos os combatentes. |
| Misturas | [Parcial] | Vínculo entre exatamente dois Alchemons; bônus em HP e energia, não em todos os atributos. |
| Compostos iônicos e covalentes | [Parcial] | Regras químicas suportam grupos de até quatro Alchemons e até quatro elementos distintos; transferência de atributos ainda usa 70% fixos. |
| Captura | [Parcial] | Fórmula e preservação da instância implementadas; métodos de captura ainda são categorias provisórias. |
| Ataques por nível | [OK]/[Parcial] | Desbloqueio por nível e limite de quatro golpes implementados; a escolha de substituição depende da interface. |
| XP e níveis | [OK] | Curva de XP acumulada N³, recompensa por derrota e distribuição ao grupo vivo do lado que venceu a ação. |
| Insígnias e obediência | [Parcial] | Insígnia do Metal é concedida; regras de obediência não foram identificadas. |
| Economia e loja | [OK]/[Parcial] | Compra e venda implementadas; itens e valores ainda precisam de balanceamento. |
| PC e armazenamento | [Parcial] | Troca de equipe, armazenamento e configuração de vínculos; sem caixas organizadas. |
| Cura | [Parcial] | NPC Enfermeiro restaura HP e energia; não há cena de hospital ou teleporte após derrota. |
| Salvamento | [OK] | JSON, gravação atômica, backup, posição, inventário e progresso de NPCs. |
| Menus | [Parcial] | Menu unificado e páginas funcionais; opções previstas originalmente não estão todas presentes. |
| Testes automatizados | [Extra] | Há suítes GdUnit4. A contagem de testes diverge entre o GDD e a documentação técnica e precisa ser reconciliada. |

---

## 1. Visão geral

Alchemon é um jogo 3D de captura e colecionismo de criaturas inspirado no gênero *creature capture*. Cada criatura representa um elemento químico da Tabela Periódica. As propriedades químicas dos elementos são utilizadas como referência para atributos, ataques, formação de vínculos e mecânicas térmicas.

A proposta combina exploração, captura, treinamento, combate por turnos e experimentação com combinações químicas. O objetivo pedagógico é apresentar conceitos de Química Geral por meio de sistemas que o jogador utiliza para progredir.

### 1.1 Público-alvo

- Estudantes do Ensino Médio;
- adultos interessados em Química;
- jogadores interessados em jogos de captura e treinamento de criaturas.

### 1.2 Direção visual e áudio

A direção visual utiliza modelos 3D low-poly com referências estéticas à era PSX e a jogos como *Digimon World*. A trilha sonora deve acompanhar o tom de aventura.

- **Visual 3D low-poly:** [Pendente] não implementado.
- **Áudio:** [Pendente] não implementado.

### 1.3 Objetivos do jogador

| Objetivo | Status |
|---|---|
| Capturar e colecionar Alchemons | [Parcial] sistema de captura funcional, catálogo ainda limitado. |
| Treinar Alchemons e desbloquear ataques | [OK] progressão e aprendizado de ataques implementados. |
| Formar Misturas e Compostos | [Parcial] regras implementadas, com limitações de balanceamento e integração. |
| Conquistar insígnias de ginásio | [Parcial] existe a Insígnia do Metal. |
| Derrotar o campeão da Super Liga | [Pendente] |
| Localizar criaturas raras ou lendárias | [Pendente] |
| Recuperar elementos artificiais fugitivos | [Pendente] |

---

## 2. Estrutura do jogo e cenários

O jogo é dividido em cenários independentes, sem um mundo aberto contínuo. A cena principal mantém o jogador, a câmera, os seguidores, os gerenciadores de cena e os pontos de ancoragem utilizados pelo combate.

### 2.1 Transição entre cenários — [OK]

`SceneDoor` detecta a entrada do jogador e solicita a mudança ao `SceneManager`. O gerenciador remove a fase atual, instancia a próxima em `LevelHolder` e posiciona o jogador no `Marker3D` indicado.

O sistema também registra a fase, posição e rotação do jogador para retomada após o carregamento de um salvamento.

Fases identificadas no GDD existente:

- `scene_1.tscn`: NPCs, loja, Enfermeiro, ginásio e área de mato alto;
- `scene_2.tscn`: segunda fase de teste.

**Ponto de atenção:** as portas devem ser posicionadas de modo que o ponto de entrada não sobreponha a área de saída, evitando transições repetidas.

---

## 3. Exploração

### 3.1 Controles

O jogador é um `CharacterBody3D` composto por componentes de movimentação, interação, inventário e integração com o combate.

| Entrada | Ação | Status |
|---|---|---|
| W/A/S/D e setas | Caminhar em oito direções | [OK] |
| E | Interagir com itens, NPCs e estações | [OK] |
| Tab | Abrir o menu unificado | [OK] |
| F5 / F9 | Salvar / carregar rapidamente | [OK] |

Os menus apenas aceitam navegação por teclado.

### 3.2 Câmera

A câmera mantém altura e ângulo fixos e acompanha o jogador por uma zona morta, com parâmetros de velocidade de seguimento e distância de reposicionamento. Não há controle livre de câmera pelo jogador.

O comportamento atual não corresponde a uma câmera rigidamente presa atrás do avatar; o seguimento utiliza zona morta.

### 3.3 Movimentação e colisões — [OK]

O jogador utiliza colisões do cenário para impedir a passagem por obstáculos. Não existe sistema de pulo como ação de exploração.

### 3.4 Itens e NPCs — [OK]/[Extra]

- Itens coletáveis são identificados pelo sistema de interação e adicionados ao inventário.
- NPCs apresentam diálogos com texto progressivo e permitem avançar ou encerrar a exibição.
- Há diálogos de confirmação Sim/Não, utilizados pelo Enfermeiro.
- NPCs podem assumir os papéis de treinador, líder de ginásio, lojista e Enfermeiro. Esses papéis são configurados nos pontos de spawn.
- NPCs derrotados recebem identificadores persistentes para impedir que o mesmo combate seja iniciado novamente após o progresso ser salvo.

### 3.5 Estruturas do mapa — [Parcial]

Loja, cura e ginásio são representados por NPCs e pontos de interação dentro das fases. Não foram identificadas cenas independentes completas para hospital, loja ou ginásio. 

## 3.6. Seguidores de Alchemons

**Estado: Parcial**

Os Alchemons integrantes da equipe podem acompanhar o personagem durante a exploração. O gerenciamento dos seguidores é realizado pelo sistema `FollowerManager`, responsável por instanciar os personagens correspondentes às criaturas da equipe e posicioná-los ao redor do jogador.

O posicionamento utiliza marcadores predefinidos, permitindo que os seguidores mantenham uma formação básica durante a movimentação. A posição e a rotação dos personagens são atualizadas de maneira interpolada, evitando deslocamentos abruptos. Caso a distância entre um seguidor e sua posição esperada ultrapasse determinado limite, o sistema realiza seu reposicionamento para evitar que permaneça excessivamente distante do jogador.

A atualização da equipe é integrada ao sistema de sinais do jogo. Quando ocorre uma alteração na composição do grupo, o gerenciador recebe a notificação correspondente e atualiza os seguidores presentes no cenário.

Durante o combate, os seguidores deixam temporariamente suas posições de exploração e são direcionados aos marcadores específicos da arena. Após o encerramento do confronto, retornam à formação de acompanhamento.

A implementação atual utiliza dois marcadores de acompanhamento, limitando a representação simultânea de seguidores a duas criaturas. O sistema não contempla, nesta versão, comandos individuais de movimentação, configuração manual de formação ou navegação autônoma avançada para contornar obstáculos.

---

## 4. Encontros e início de combate

O sinal `CombatSignal.combat_start` inicia a integração entre exploração e combate. `CombatSceneManager` posiciona os participantes nos pontos de batalha e prepara equipe, inventário, banco de espécies, armazenamento e vínculos.

### 4.1 Encontros com treinadores — [Parcial]

O combate começa quando o jogador entra na área `CombatCollision` do NPC. A implementação utiliza uma área de colisão, não um cone de visão.

O NPC define o nível e as espécies adversárias. Após a derrota, seu identificador é registrado e o encontro é desativado. Líderes de ginásio podem conceder uma insígnia.

### 4.2 Encontros selvagens — [Parcial]

`WildernessEncounter` utiliza uma área configurável e uma rolagem temporal:

- intervalo de verificação configurável;
- chance de encontro configurável;
- exigência de movimento do jogador;
- possibilidade de rolagem ao entrar na área;
- intervalo de recarga após o combate;
- bloqueio de novos encontros durante uma batalha;
- seleção de espécie e nível a partir dos parâmetros da área.

A lista de espécies é selecionada de forma uniforme no estado documentado. Tabelas ponderadas e específicas para cada região permanecem como trabalho futuro.

---

## 5. Sistema de combate

O combate utiliza formato 2×2, com até duas criaturas de cada lado. O estado da batalha é separado dos recursos persistentes das criaturas.

### 5.1 Fluxo de turno — [OK]

A máquina de fases controla o ciclo:

`ENCOUNTER_START → SELECTING_ACTIONS → RESOLVING_ACTIONS → END_OF_ROUND → SELECTING_ACTIONS / COMBAT_OVER → VICTORY / DEFEAT`

1. **Iniciativa:** calculada por criatura e utilizada para ordenar as ações.
2. **Seleção:** o jogador escolhe comandos e alvos; a IA seleciona ações para seus participantes.
3. **Resolução:** as regras produzem resultados, e `CombatResultApplier` aplica as alterações ao estado da batalha.
4. **Encerramento:** o combate termina quando um dos lados não possui participantes vivos.

A iniciativa é calculada no início do combate; não foi identificada uma nova rolagem obrigatória a cada rodada.

### 5.2 Ações disponíveis — [Parcial]

- **Ataque:** utiliza um dos golpes equipados, respeitando o custo de energia.
- **Item:** utiliza itens válidos da mochila em aliados.
- **Captura:** permite tentar capturar criaturas selvagens; não deve ser utilizada contra treinadores.
- **Fuga:** utiliza chance fixa de sucesso de 5/6. A implementação consultada não restringe a ação a encontros selvagens.

### 5.3 Vitória e derrota — [Parcial]

A tela de recompensas é exibida antes de o controle retornar à exploração.

- Vitórias contra treinadores concedem 100 moedas.
- Encontros selvagens não concedem moedas no estado documentado.
- A derrota encerra o combate e retorna à exploração.
- Não foi identificado teletransporte automático para um hospital após a derrota.
- Criaturas derrotadas não são automaticamente revividas no início do combate seguinte.

---

## 6. Sistema de tipos — [OK]

Os tipos de combate são Metal, Ametal e Metaloide. A relação de efetividade segue o ciclo:

`Metal > Metaloide > Ametal > Metal`

A efetividade é calculada entre o tipo do ataque e o tipo da espécie atingida. Ataques contra o próprio tipo são neutros.

---

## 7. Atributos e dados dos Alchemons

### 7.1 Atributos-base e propriedades químicas — [Parcial]

Os atributos-base dos Alchemons estabelecem correspondências entre parâmetros de combate e propriedades químicas dos elementos. Essas relações traduzem grandezas da Química em valores utilizados pelas regras do jogo; os valores-base resultantes também dependem das faixas de normalização e das decisões de balanceamento do sistema.

| Atributo no Jogo | Equivalência Química | Conceito Químico Representado |
|---|---|---|
| **HP Base** | **Entalpia Molar de Atomização ($\Delta H^\circ_{at}$)** / **Energia de Coesão** | Quantidade de energia necessária para romper a rede cristalina/covalente e separar 1 mol da substância em átomos gasosos isolados. |
| **Ataque Base** | **Índice de Reatividade Química ($R_{quim}$)** | Avidez do elemento em transformar sua estrutura eletrônica — dada pela **Afinidade Eletrônica** em ametais ou pelo inverso da **Energia de Ionização** em metais. |
| **Defesa Base** | **Primeira Energia de Ionização ($I_1$)** | Quantidade mínima de energia necessária para remover o elétron de valência mais externo de um átomo neutro no estado gasoso. |
| **Velocidade Base** | **Fator Cinético-Eletrônico ($K_{cin} = \frac{\chi}{\sqrt{M}}$)** | Razão entre a **Eletronegatividade de Pauling** ($\chi$, rapidez de atração eletrônica) e a raiz da **Massa Atômica** ($M$, inércia cinética). |
| **Energia de Ação (EV)** | **Elétrons na Camada de Valência** | Número de elétrons presentes no nível energético ocupado mais externo do átomo, responsáveis diretos pelas ligações e reações. |

#### Detalhamento dos conceitos químicos

1. **HP Base → Entalpia Molar de Atomização ($\Delta H^\circ_{at}$)**
   - **No jogo:** mede o reservatório de integridade física e a resistência do Alchemon a ser nocauteado ou desestruturado por ataques na arena.
   - **Conceito químico:** a entalpia de atomização quantifica a variação de energia necessária para separar completamente 1 mol de uma substância em seu estado padrão em átomos gasosos neutros e isolados. Elementos com forte coesão reticular metálica ou redes de ligações covalentes estendidas exigem grande aporte energético para quebrar sua estrutura, resultando em um **HP elevado**.

2. **Ataque Base → Índice de Reatividade Química ($R_{quim}$)**
   - **No jogo:** define o potencial de causar dano direto e forçar transformações bruscas de estado no oponente.
   - **Conceito químico:** a reatividade reflete a tendência espontânea do átomo de alterar sua configuração eletrônica para atingir maior estabilidade. Em ametais, é impulsionada pela **Afinidade Eletrônica** (energia liberada ao capturar um elétron no estado gasoso); em metais, pela facilidade de oxidar e doar elétrons (baixa energia de ionização).

3. **Defesa Base → Primeira Energia de Ionização ($I_1$)**
   - **No jogo:** suprime o dano sofrido e protege contra a remoção forçada de carga ou indução de efeitos de status.
   - **Conceito químico:** é a quantidade de energia necessária para remover o elétron menos fortemente preso ao núcleo de um átomo isolado no estado gasoso. Elementos com elevada $I_1$ (como os gases nobres) mantêm seus elétrons fortemente atraídos e resistem a perturbações externas, garantindo uma **Defesa elevada**.

4. **Velocidade Base → Fator Cinético-Eletrônico ($K_{cin} = \frac{\chi}{\sqrt{M}}$)**
   - **No jogo:** determina a prioridade de iniciativa na rodada e amplia a taxa de esquiva passiva da criatura.
   - **Conceito químico:** integra a **Eletronegatividade** (capacidade de atrair densidade eletrônica em uma ligação) com o princípio da Teoria Cinética dos Gases e da efusão de Graham, no qual a velocidade de dispersão molecular é inversamente proporcional à raiz da **Massa Atômica** ($M$). Átomos leves e fortemente eletronegativos (como o Hidrogênio) possuem alta mobilidade e velocidade de reação.

5. **Energia de Ação (EV) → Elétrons na Camada de Valência**
   - **No jogo:** estabelece o teto de recursos gastos por turno para executar habilidades de combate e sustentar a fusão em Composto.
   - **Conceito químico:** são os elétrons que ocupam a camada eletrônica principal $n$ mais externa. Por serem os elétrons envolvidos na formação de ligações iônicas e covalentes, eles fornecem a referência conceitual para a capacidade de interação do átomo com outros elementos.

**Nota de implementação:** a correspondência entre Energia de Ação e elétrons de valência é conceitual. No código, o limite de energia utilizado pelo combate é armazenado no campo próprio da ficha da espécie (`energia_de_acao`); não se deve afirmar que esse limite é recalculado automaticamente a partir da contagem de elétrons de valência sem que essa integração esteja efetivamente implementada.


### 7.2 Fórmulas de atributos — [Parcial]

Para Vida, Ataque, Defesa e Velocidade Mecânica, o código utiliza:

$$
\mathrm{Stat}(B, IV, N) =
\left\lfloor 0{,}01(2B+IV)N \right\rfloor + 5
$$

Onde:

- $B$: atributo-base da espécie;
- $IV$: valor individual sorteado;
- $N$: nível da criatura.

O IV é sorteado entre 1 e 31 na criação da instância.

**HP:** o comportamento registrado no código é calculado a partir do HP-base e da diferença entre o atributo calculado no novo nível e no nível anterior. Portanto, o HP no nível 1 permanece igual ao HP-base da ficha. Essa implementação diverge da fórmula de HP originalmente proposta no GDD e deve ser considerada a referência do protótipo até que uma decisão de projeto altere o código.

### 7.3 Personalidades — [Extra]

As instâncias recebem uma personalidade que aumenta um atributo em 10% e reduz outro em 10%. As personalidades identificadas no GDD existente são:

- neutral;
- bold;
- stoic;
- hasty;
- calm;
- keen.

A personalidade é sorteada na criação da criatura e integra os dados individuais da instância.

### 7.4 Energia de ação — [Parcial]

A energia é representada no combate por `valence_electrons`, com limite associado à ficha da espécie. Os ataques consomem energia conforme o custo cadastrado. O valor atual persiste entre combates e é restaurado pelo Enfermeiro.

Quando a energia chega a zero, o ataque é substituído por Slap. Não foi identificado consumo adicional de energia ao receber dano.

### 7.5 Cadastro de uma nova espécie

Para cadastrar uma espécie, preencher os dados correspondentes no recurso `AlchemonSheet` e nos recursos associados:

1. **Identificação:** nome da criatura, elemento químico, símbolo e número atômico.
2. **Classificação:** tipo de combate e categoria química.
3. **Propriedades químicas:** massa atômica, elétrons de valência, alvo de estabilidade, eletronegatividade e estados de oxidação.
4. **Atributos-base:** HP, Ataque, Defesa, Velocidade Mecânica e Energia de Ação.
5. **Propriedades térmicas:** ponto de fusão, ponto de ebulição e calor específico, conforme os campos do recurso.
6. **Combate:** ataques associados, poder, tipo, custo de energia e nível de desbloqueio.
7. **Progressão:** recompensa de XP.
8. **Representação:** modelo 3D, retrato e demais recursos visuais.

UID, nível, IV, personalidade, HP atual, energia atual e lista de golpes equipados são dados da instância individual, não da espécie.

### 7.6 Elementos documentados no GDD

O documento anterior apresenta seis elementos de referência:

| Elemento | Símbolo | Número atômico | Categoria |
|---|---|---:|---|
| Hidrogênio | H | 1 | Ametal |
| Oxigênio | O | 8 | Ametal |
| Silício | Si | 14 | Metaloide |
| Arsênio | As | 33 | Metaloide |
| Ferro | Fe | 26 | Metal de transição |
| Ouro | Au | 79 | Metal de transição |

Os valores detalhados de massa, eletronegatividade, estados de oxidação, propriedades térmicas e atributos-base devem permanecer associados às fichas individuais e ser revisados com fontes químicas confiáveis.

## 7.6. Estrutura de dados de espécies e instâncias

**Estado: Implementado**

O sistema de Alchemons diferencia os dados gerais de uma espécie das informações particulares de cada criatura capturada pelo jogador.

A estrutura `AlchemonSheet` representa os dados associados à espécie. Ela reúne propriedades que são compartilhadas por todas as criaturas daquela espécie, como sua identificação, características químicas, atributos-base e informações utilizadas para determinar seu comportamento no jogo.

Já a estrutura `AlchemonInstance` representa uma criatura individual. Cada instância possui um identificador único (UID), que permite diferenciá-la de outras criaturas da mesma espécie e preservar sua identidade durante operações de armazenamento, transferência e combate.

Entre os dados associados a uma instância estão:

- Identificador único;
- Espécie correspondente;
- Apelido;
- Nível;
- Experiência acumulada;
- Valores individuais (IVs);
- Personalidade;
- Pontos de vida atuais;
- Energia atual;
- Ataques conhecidos.

Essa separação permite que diferentes criaturas da mesma espécie apresentem características individuais sem duplicar os dados gerais da espécie.

Os atributos derivados são calculados a partir dos dados-base e das características individuais da instância. Dessa forma, os valores calculados não precisam ser tratados como informações permanentes independentes dos parâmetros que os originam.

## 7.7. Geração e atualização dos atributos

**Estado: Parcial**

A geração dos atributos dos Alchemons utiliza as propriedades químicas associadas às espécies. O sistema `AlchemonStatGenerator` participa desse processo, enquanto `AlchemonSheet` disponibiliza a operação de regeneração dos atributos-base.

A geração depende da disponibilidade e da validade dos dados químicos necessários. Quando as propriedades exigidas não estão disponíveis ou apresentam valores inválidos, o processo pode falhar, evitando que atributos sejam produzidos a partir de informações incompletas.

Os atributos-base são utilizados posteriormente no cálculo dos valores de cada criatura, considerando também fatores individuais e de progressão, como nível e IVs.

É importante distinguir a geração dos atributos-base da atualização dos atributos de uma instância. Os primeiros são derivados das características da espécie, enquanto os valores individuais dependem dos parâmetros específicos de cada criatura.

A regeneração dos atributos-base não deve ser confundida com um recálculo indiscriminado durante cada turno de combate. O combate utiliza os valores resultantes dos sistemas de atributos e fórmulas, preservando a separação entre configuração da espécie, progressão individual e resolução das ações.

### 7.7.1. Energia de ação e elétrons de valência

A energia de ação e os elétrons de valência são informações distintas dentro do sistema.

A energia de ação representa um recurso utilizado durante o combate e é armazenada como um atributo próprio da instância. Seu valor participa do controle das ações disponíveis para a criatura.

Os elétrons de valência, por sua vez, representam uma propriedade química da espécie e são utilizados em regras relacionadas à química e ao comportamento de determinadas mecânicas, incluindo interações associadas à energia disponível.

Portanto, os elétrons de valência não devem ser descritos como se fossem diretamente o valor máximo de energia de ação. A relação entre essas propriedades deve ser explicada conforme as fórmulas específicas implementadas para cada mecânica.

---

## 8. Temperatura e estados físicos

### 8.1 Temperatura de combate — [Parcial]

O sistema utiliza Kelvin. A temperatura inicial da arena registrada no GDD anterior é 273,15 K.

Quando um ataque acerta, o código calcula um incremento térmico:

$$
\Delta T_{\text{golpe}} =
\left(\frac{N}{10}+1\right)
\left(\frac{P}{10}\right)
\left(\frac{A}{100}\right)
$$

Onde $N$ é o nível do atacante, $P$ é o poder do golpe e $A$ é o Ataque do atacante. O valor é decimal; não há arredondamento por `floor` nessa função.

O valor térmico do golpe é convertido em energia $Q$ por um fator de escala de balanceamento. Para criaturas individuais, a variação de temperatura segue:

$$
\Delta T = \frac{Q}{m \cdot c_p}
$$

Onde $m$ é a massa atômica utilizada pelo sistema e $c_p$ é o calor específico cadastrado.

### 8.2 Transições de estado físico — [OK]

As criaturas individuais podem transitar entre sólido, líquido e gasoso conforme a temperatura e os pontos de fusão e ebulição da ficha.

As transições implementadas provocam dano calculado sobre o HP máximo:

| Transição | Parcela do HP máximo | Parcela por nível |
|---|---:|---:|
| Sólido → Líquido (fusão) | 10% | +1 × nível |
| Líquido → Gasoso (ebulição) | 20% | +2 × nível |
| Gasoso → Líquido (condensação) | 15% | +1,5 × nível (arredondamento inteiro do código) |
| Líquido → Sólido (solidificação) | 10% | +1 × nível |

A mudança de estado pode percorrer mais de uma transição em um único aquecimento ou resfriamento, aplicando o dano de cada etapa atravessada.

### 8.3 Temperatura dos Compostos — [Parcial]

Um Composto possui temperatura própria, separada da temperatura individual de seus participantes. Suas propriedades térmicas são calculadas no momento da formação:

- massa total: soma das massas dos participantes;
- ponto de fusão e ebulição: médias ponderadas pela massa;
- calor específico: parâmetro de balanceamento de acordo com o tipo de ligação;
- limite de surto térmico: definido pelo tipo de ligação;
- temperatura de cisão: calculada conforme a ligação iônica ou covalente.

A mudança de estado físico do Composto provoca dano de transição no participante ativo do vínculo.

### 8.4 Ruptura térmica e Sobrecarga — [Parcial]

A cisão do Composto ocorre quando a temperatura interna alcança a temperatura de cisão ou quando um único golpe provoca uma variação térmica superior ao limite de surto.

As fórmulas registradas no código são:

**Ligação iônica:**

$$
T_{\text{cisão}} = T_{\text{ebulição do ânion}} + 250|\Delta E| + 100|Z_{\text{cátion}}|
$$

**Ligação covalente:**

$$
T_{\text{cisão}} = \max(T_{\text{ebulição dos participantes}}) + 150P
$$

Onde $\Delta E$ é a diferença de eletronegatividade, $Z_{\text{cátion}}$ é a carga positiva de referência do cátion e $P$ é a maior ordem de ligação compartilhada identificada no Composto.

Após a cisão:

- o vínculo é desfeito;
- os participantes sobreviventes são liberados;
- ocorre choque térmico de 20 pontos de dano nos participantes elegíveis;
- cada Alchemon recebe o choque no máximo uma vez por combate;
- inicia-se Sobrecarga Térmica por dois turnos completos;
- os participantes liberados herdam a temperatura interna do Composto.

Os valores de calor específico, limites de surto e dano de choque são parâmetros de balanceamento do jogo, não constantes físico-químicas universais.

---

## 9. Misturas e Compostos

Os vínculos são configurados no PC e revalidados quando o combate é iniciado. O sistema mantém o vínculo no estado transitório de batalha, sem gravar os bônus temporários nos atributos permanentes da instância.

### 9.1 Misturas — [Parcial]

Uma Mistura é formada por exatamente dois Alchemons quando a combinação não satisfaz as regras de formação de um Composto iônico ou covalente.

Exemplos de combinações que podem resultar em Mistura incluem metal + metal, combinações com metaloides, gases nobres ou pares sem ligação válida segundo o modelo do jogo.

Efeito atual:

- +8 no HP máximo de cada participante;
- +8 no HP atual de cada participante;
- +8 na energia máxima de cada participante;
- +8 na energia atual de cada participante.

### 9.2 Compostos iônicos e covalentes — [Parcial]

`CompoundRules` classifica as combinações e calcula a composição química. A estação de alquimia aceita grupos de dois a quatro Alchemons.

Limites identificados:

- até quatro Alchemons no grupo;
- até quatro elementos químicos distintos;
- até seis unidades de cada elemento;
- até doze átomos na composição calculada.

As quantidades estequiométricas são calculadas pelo sistema. Criaturas repetidas do mesmo elemento contribuem para a quantidade daquele elemento na fórmula.

**Ligação iônica:** ocorre entre metais e ametais quando a diferença de eletronegatividade atinge o limiar de 2,0 e as cargas podem ser neutralizadas. O sistema procura estados de oxidação e quantidades que resultem em carga total zero.

**Ligação covalente:** ocorre entre ametais quando a diferença de eletronegatividade é inferior ao limiar de 2,0. O algoritmo procura uma composição e ordens de ligação que satisfaçam as capacidades de ligação do modelo.

O sistema inclui fórmulas conhecidas para combinações como H₂, O₂, O₃, H₂O, NH₃, HCl, CH₄, CO₂, NaCl, MgCl₂, Na₂O, MgO e Al₂O₃, entre outras registradas em `CompoundRules`.

A classificação didática é uma simplificação: não substitui uma descrição química completa de estruturas moleculares, ressonância, coordenação ou exceções à regra do octeto.

### 9.3 Participante ativo, cátion e parceiros — [Parcial]

`BondRules` seleciona o participante ativo do Composto. A regra atual escolhe o participante de maior nível, evitando selecionar um metal como ativo quando há metal no grupo.

Os participantes não ativos ficam inativos durante o vínculo. No caso iônico, o metal é marcado como cátion e recebe as propriedades de proteção previstas pelo sistema de combate, incluindo não ser selecionado como alvo direto.

## 9.4. Transferência de atributos entre Alchemons

**Estado: Parcial**

O sistema de alquimia permite realizar operações envolvendo Alchemons e compostos, incluindo a transferência de determinadas características entre criaturas participantes.

Na implementação atual, a transferência de atributos considera os valores máximos e atuais de pontos de vida e energia dos Alchemons envolvidos. O cálculo utiliza uma proporção de 70% dos valores dos parceiros, conforme as regras implementadas no sistema de compostos.

A transferência deve preservar a distinção entre os atributos máximos e os valores atuais dos recursos. Isso evita que o cálculo de um atributo máximo seja tratado como se fosse equivalente à quantidade de recurso disponível naquele momento.

A fórmula de transferência deve ser documentada de acordo com a implementação vigente de `compound_rules.gd`. Propostas de fórmulas alternativas que considerem diferenças de eletronegatividade, carga ou outras propriedades químicas devem ser identificadas como alterações futuras, caso ainda não estejam presentes no código.


### 9.5 Liberação dos participantes — [Parcial]

Quando o participante ativo cai, os parceiros são liberados. A regra atual restaura os participantes liberados com 30% do HP máximo e utiliza a energia do participante que caiu, com um valor mínimo de fallback quando necessário.

A cisão térmica também desfaz o vínculo e aplica choque térmico conforme as regras da seção 8.

---

## 10. Ataques e aprendizado

### 10.1 Cadastro e lista de ataques — [Parcial]

Os ataques possuem identificador, nome, poder, custo de energia, tipo e nível de desbloqueio. O banco global de ataques é utilizado para compor uma lista comum de golpes, ordenada pelo nível necessário.

Ataques de debug não entram na lista normal.

### 10.2 Limite de golpes — [OK]

Cada instância pode manter até quatro ataques equipados. Na criação, o sistema seleciona os ataques já desbloqueados até o nível atual, respeitando o limite de quatro.

### 10.3 Aprendizado por nível — [OK]/[Parcial]

Quando uma criatura alcança um nível com novo ataque disponível:

- se houver espaço, o golpe é adicionado automaticamente;
- se o conjunto estiver cheio, o golpe fica pendente para o jogador;
- o jogador pode substituir um golpe equipado ou recusar o novo aprendizado;
- para adversários controlados pela IA, o sistema substitui automaticamente o golpe de menor poder.

A lógica de aprendizado está implementada em `AttackLearning` e é chamada durante o avanço de nível.

### 10.4. Dano, crítico e erro — [Implementado]

O dano causado por ataques é calculado considerando o nível do atacante, o poder do golpe, o atributo de Ataque, a Defesa do alvo e a efetividade elemental. O cálculo utiliza uma fórmula baseada nesses parâmetros, na qual a Defesa reduz o dano recebido e a efetividade elemental modifica o resultado conforme a relação entre os elementos envolvidos.

A fórmula de dano-base é:

$$
\[ D_{\text{base}}= \left\lfloor \left( \frac{ \left(\frac{2N}{5}+2\right) \cdot P \cdot \frac{A}{D_f} }{50} +2 \right) \cdot E \right\rfloor \]
$$

Em que \(N\) representa o nível do atacante, \(P\) o poder do ataque, \(A\) o Ataque do atacante, \(D_f\) a Defesa do alvo e \(E\) a efetividade elemental.

Após o cálculo do dano-base, existe a possibilidade de ocorrência de um acerto crítico, com probabilidade de 12,5%. Quando ocorre, o dano é multiplicado por 1,5. A chance de erro é de aproximadamente 16,67%.

Quando o atacante possui zero ou menos elétrons de valência, o ataque selecionado é substituído pelo movimento Slap, que causa 10 pontos de dano fixo e não possui custo de energia. Essa exceção não considera efetividade elemental, mas ainda permite acertos críticos.

---

## 11. Captura de criaturas

### 11.1 Ferramentas de captura

A captura utiliza ferramentas que representam processos físicos e químicos de separação e transformação da matéria. Cada ferramenta possui uma afinidade específica com determinadas categorias de Alchemons, influenciando a probabilidade de sucesso da captura.

| Item | Categoria | Fundamentação química | Aplicação no jogo | Estado |
|---|---|---|---|---|
| **Cristalizador Molar** | Separação física | Cristalização: formação de estruturas cristalinas pela precipitação de um soluto, geralmente provocada pela evaporação do solvente ou pelo resfriamento da solução. | Ferramenta de captura baseada na separação e organização da matéria em estruturas cristalinas. A categoria de Alchemon compatível ainda precisa ser definida. | Planejado |
| **Ampola Eletrofílica** | Reagente de atração química | Espécies eletrofílicas apresentam deficiência eletrônica e interagem com regiões de elevada densidade eletrônica. | Ferramenta especializada na captura de Alchemons do tipo Ametal, conforme a abstração química adotada pelo jogo. | Planejado |
| **Célula de Eletrólise Portátil** | Separação eletroquímica | Eletrólise: processo não espontâneo que utiliza corrente elétrica para promover reações de oxidação e redução. | Ferramenta de captura associada aos Alchemons do tipo Metal, representando a redução de espécies iônicas e a obtenção de elementos em estado neutro. | Planejado |

### 11.2 Multiplicadores de captura

A compatibilidade entre a ferramenta utilizada e o tipo do Alchemon determina o multiplicador aplicado à fórmula de captura.

| Condição | Multiplicador atual ($X$) | Descrição |
|---|---:|---|
| Ferramenta compatível | 255 | Maior probabilidade de sucesso. |
| Ferramenta incompatível | 127 | Menor probabilidade de sucesso. |

A fórmula considera também o HP atual e máximo do alvo, aumentando a probabilidade de captura conforme sua integridade diminui.

A definição dos multiplicadores definitivos e a associação entre as três ferramentas e os tipos de Alchemon devem ser consolidadas durante o balanceamento.

---


### 11.3 Fórmula de captura — [OK]

O valor de captura aumenta conforme o HP do alvo diminui:

$$
a =
\max\left(
\left\lfloor
\frac{(3HP_{\max}-2HP_{\text{atual}})X}{3HP_{\max}}
\right\rfloor,
1
\right)
$$

O resultado é limitado ao intervalo de 1 a 255. Quando necessário, o sistema reduz os termos para caber no limite de oito bits. A rolagem ocorre entre 0 e 254, e a captura é bem-sucedida quando o valor sorteado é menor que $a$.

### 11.4 Preservação da instância — [OK]

A captura preserva a instância exata utilizada no combate, incluindo UID, IV, personalidade, nível e estado de HP. O HP armazenado não pode ser inferior a 1. A instância é transferida para `CapturedStorage`.

---

## 12. Progressão, experiência e níveis

### 12.1 Curva de experiência — [OK]

A experiência acumulada necessária para alcançar o nível $N$ segue a curva cúbica:

$$
XP_{\text{acumulada}}(N)=N^3
$$

O custo para avançar do nível $N$ para $N+1$ é:

$$
XP_{\text{próximo}}=(N+1)^3-N^3
$$

O excedente de experiência permanece após o avanço, e uma única recompensa pode conceder múltiplos níveis.

### 12.2 Experiência por derrota — [OK]

A recompensa utiliza a fórmula:

$$
XP = \left\lfloor \frac{a \cdot b \cdot L}{10} \right\rfloor
$$

Onde:

- $a=1$ em encontros selvagens;
- $a=1{,}5$ em batalhas contra treinadores;
- $b$ é a recompensa-base de XP da espécie derrotada;
- $L$ é o nível da criatura derrotada.

O resultado possui mínimo de 1 ponto de experiência.

### 12.3 Distribuição de experiência — [OK]

A implementação atual concede a experiência aos participantes vivos do lado responsável pela derrota do alvo, não apenas à criatura que executou o golpe final. Isso inclui os membros vivos da equipe do jogador e, conforme o lado que realizou a ação, os participantes vivos da equipe adversária.

### 12.4 Progressão dos Atributos — [OK]

A progressão dos atributos dos Alchemon é determinada pelo atributo-base da espécie, pelo valor individual (IV) da criatura e pelo seu nível. Essa abordagem permite que criaturas da mesma espécie apresentem diferenças de desempenho, mesmo quando possuem o mesmo nível.

A fórmula utilizada para calcular os atributos finais é:

$$
\[
A_{\text{final}} =
\left\lfloor
0{,}01 \cdot (2B + IV) \cdot N
\right\rfloor + 5
\]
$$

Onde:

- \(A_{\text{final}}\): valor final do atributo utilizado durante o combate;
- \(B\): atributo-base da espécie;
- \(IV\): valor individual da criatura;
- \(N\): nível atual do Alchemon;
- \(\lfloor x \rfloor\): operação de arredondamento para baixo.

### Exemplo de progressão

Considerando um Alchemon com atributo-base igual a 50 e valor individual (IV) igual a 15, a fórmula pode ser simplificada para:

$$
\[
A_{\text{final}} = \lfloor 1{,}15N \rfloor + 5
\]
$$

A tabela apresenta a evolução do atributo conforme o nível da criatura:

| Nível | Atributo final |
|---:|---:|
| 1 | 6 |
| 10 | 16 |
| 20 | 28 |
| 30 | 39 |
| 40 | 51 |
| 50 | 62 |
| 60 | 74 |
| 70 | 85 |
| 80 | 97 |
| 90 | 108 |
| 100 | 120 |

### Relação entre atributos-base e atributos finais

É importante distinguir os atributos-base dos atributos finais. Os atributos-base representam as características químicas associadas à espécie e determinam seu potencial inicial de desenvolvimento. Já os atributos finais correspondem aos valores efetivamente utilizados durante o combate, sendo influenciados pelo nível e pelos valores individuais da criatura.

Dessa forma, Alchemon de uma mesma espécie podem apresentar diferenças de desempenho em razão de seus IVs, enquanto espécies distintas mantêm características próprias decorrentes de suas propriedades químicas.

No exemplo utilizado para demonstrar a fórmula de dano, foram considerados Ataque e Defesa iguais a 50. Esses valores representam atributos finais de combate, e não necessariamente os atributos-base das espécies. Com atributo-base 50 e IV 15, por exemplo, uma criatura alcança aproximadamente 50 pontos de atributo no nível 40.

Essa separação permite que a progressão dos Alchemon combine as propriedades químicas de cada elemento com o desenvolvimento individual das criaturas.

### 12.5 Insígnias e obediência — [Parcial]

A estrutura de insígnias existe, e o NPC líder do ginásio Metal concede a Insígnia do Metal. A implementação de regras de obediência por nível e quantidade de insígnias não foi implementada.

## 13. Economia e itens

### 13.1 Moeda

O sistema econômico utiliza moedas como recurso para aquisição de ferramentas, materiais e itens consumíveis.

| Fonte | Quantidade |
|---|---:|
| Moedas iniciais | 500 |
| Vitória contra treinadores | 100 |
| Venda de itens | 50% do valor de venda cadastrado, arredondado para baixo |

Os valores estão sujeitos a ajustes durante o balanceamento da economia.

### 13.2 Itens consumíveis e ferramentas

Os itens são organizados conforme suas funções durante a exploração e o combate. As ferramentas de captura possuem utilização específica, enquanto os itens restauradores recuperam a integridade dos Alchemons.

| Item | Categoria | Fundamentação química | Efeito no jogo | Estado |
|---|---|---|---|---|
| **Cristalizador Molar** | Captura | Cristalização e separação de fases. | Permite tentar capturar Alchemons do tipo Metaloide. | OK |
| **Ampola Eletrofílica** | Captura | Interações entre espécies eletrofílicas e regiões ricas em elétrons. | Permite tentar capturar Alchemons do tipo Ametal. | OK |
| **Célula de Eletrólise Portátil** | Captura | Reações eletroquímicas não espontâneas e transferência de elétrons. | Permite tentar capturar Alchemons do tipo Metal. | OK |
| **Recarga de Valência Pequena** | Recuperação de HP | Representação da recomposição da estabilidade eletrônica na camada de valência. | Recupera 30 pontos de HP de um Alchemon. | OK |
| **Recarga de Valência Grande** | Recuperação de HP | Representação da recomposição da estabilidade eletrônica na camada de valência. | Recupera 100 pontos de HP de um Alchemon. | OK |

Os itens de recuperação são consumidos após a utilização e possuem efeito limitado aos seus alvos. A Recarga de Valência restaura apenas um Alchemon, enquanto a Ponte Salina Reconstituinte beneficia simultaneamente os dois integrantes da equipe.

### 13.3 Lojas e comercialização

O jogador pode adquirir e vender itens por meio de NPCs lojistas.

| Operação | Regra |
|---|---|
| Compra | O jogador paga o valor de venda cadastrado no item. |
| Venda | O lojista paga metade do valor cadastrado, com arredondamento para baixo. |
| Itens sem valor comercial | Itens com valor igual ou inferior a zero não podem ser negociados. |

---

## 14. PC e armazenamento de criaturas

O PC permite acessar páginas de alquimia, armazenamento e saída.

- **Equipe:** limite atual de duas criaturas; o jogador não pode deixar a equipe vazia.
- **Armazenamento:** transfere instâncias entre equipe e armazenamento, preservando UID e dados individuais.
- **Alquimia:** seleciona participantes para formar Misturas ou Compostos, conforme as regras químicas.

## 14.1. Identificação e persistência das criaturas

**Estado: Implementado**

Cada Alchemon capturado possui um identificador único (UID), utilizado para reconhecer sua instância independentemente da espécie à qual pertence.

Esse identificador é importante para operações que envolvem a movimentação de criaturas entre a equipe, o armazenamento e os sistemas de combate. Dessa forma, uma criatura mantém sua identidade mesmo quando deixa de ocupar uma posição específica na equipe.

A composição da equipe e o armazenamento são administrados separadamente, permitindo que o jogador mantenha criaturas capturadas sem precisar utilizá-las simultaneamente no grupo ativo.

O sistema de persistência utiliza os identificadores das instâncias para recuperar os dados individuais das criaturas. Isso permite preservar informações como nível, experiência, apelido, personalidade, IVs, recursos atuais e ataques conhecidos.

## 14.2. Atualização da equipe e comunicação entre sistemas

**Estado: Parcial**

A alteração da composição da equipe precisa ser refletida nos sistemas que dependem dela, como a interface de gerenciamento, os seguidores durante a exploração e a preparação dos combates.

Para isso, o projeto utiliza sinais de comunicação, incluindo notificações de alteração da equipe. Esses eventos permitem que os sistemas interessados atualizem seus estados sem depender de chamadas diretas entre todos os componentes.

O sistema de seguidores, por exemplo, utiliza essas notificações para atualizar as criaturas representadas no cenário após alterações na equipe.


## 15. NPCs e diálogos

NPCs podem apresentar diálogos iniciais e falas alternativas após serem derrotados. O Enfermeiro possui fluxo de confirmação e mensagem específica após a cura.

Papéis identificados:

- treinador;
- líder de ginásio;
- lojista;
- Enfermeiro.

A persistência do estado de NPC derrotado utiliza identificadores estáveis associados à fase e ao ponto de spawn.

---

## 16. Enfermeiro
O NPC Enfermeiro solicita confirmação, aguarda o tempo configurado e executa a cura da equipe. O sistema restaura HP e energia das criaturas.


---

## 17. Salvamento e carregamento — [OK]

O sistema utiliza `GameSession` e `SaveGame`. O salvamento manual é acessado pelo menu e utiliza arquivo JSON em `user://saves/slot_1.json`.

Os dados registrados incluem:

- equipe e armazenamento;
- vínculos alquímicos;
- moedas e dados do jogador;
- tempo de jogo;
- insígnias;
- inventário;
- NPCs derrotados;
- fase, posição e rotação do jogador.

A gravação é atômica, utiliza arquivo temporário e mantém backup `.bak`. O carregamento valida os dados antes de alterar o estado da sessão, trata dados malformados e pode recuperar o backup quando o arquivo principal está corrompido.

O autosave existe como opção, mas permanece desligado por padrão no estado documentado. Atalhos F5/F9 não foram identificados.

---

## 18. Interface e menus

### 18.1 Menu unificado — [Parcial]

O menu do jogo reúne as seguintes páginas:

| Página | Conteúdo |
|---|---|
| Table | Catálogo de espécies, ficha, estatísticas e prévia 3D. |
| Bag | Itens do inventário e detalhes. |
| Alchemons | Equipe, estatísticas, ataques e informações das criaturas. |
| Player | Nome, equipe, moedas, tempo de jogo e insígnias. |
| Save | Salvamento manual. |
| Exit | Fluxo de confirmação e saída. |

A página de opções prevista no design original não foi identificada no menu atual.

### 18.2 Interface de combate — [Extra]

A interface de combate inclui comandos de ação, HUD de HP, energia, nível e XP, registro de eventos, seleção de alvo e indicadores de estado, como Selvagem, Mistura e Cátion.

A documentação visual deve ser atualizada conforme os elementos efetivamente presentes nas cenas e recursos de interface.

---

## 19. Espécies disponíveis no protótipo

O GDD anterior descreve três espécies placeholder — Metal, Ametal e Metaloide — e uma espécie de debug identificada pelo ID 999. Também documenta seis elementos químicos como referência de cadastro.

Essas duas informações representam coisas diferentes:

1. **Elementos documentados:** fichas químicas de referência descritas no GDD.
2. **Espécies utilizáveis no protótipo:** recursos efetivamente cadastrados no banco de dados e selecionáveis nas cenas.

A lista de espécies jogáveis deve ser confirmada diretamente no recurso `AlchemonDatabase` antes de cada versão de distribuição.

---

## 20. Ginásios e insígnias

Existe um NPC líder de ginásio Metal na primeira fase de teste. A vitória concede a Insígnia do Metal.

Ainda não foi identificada uma estrutura completa de ginásios como cenas independentes, progressão por múltiplas insígnias, Super Liga ou sistema de obediência associado às insígnias.

---

## 21. Arquitetura técnica

O projeto está organizado por responsabilidade:

| Diretório | Responsabilidade |
|---|---|
| `scenes/` | Cena principal, fases, portas, pontos de spawn e gerenciadores de cena. |
| `EXPLORATION/` | Jogador, componentes, câmera, NPCs, encontros e estação de alquimia. |
| `COMBAT/` | Estado da batalha, regras, fases, ações, vínculos, térmica e sincronização. |
| `DATABASE/` | Espécies, instâncias, ataques, inventário, jogador e salvamento. |
| `INTERFACES/` | Menus, HUD, comandos e páginas de interface. |
| `autoload/` | Serviços globais de sessão e sinais. |
| `test/` | Testes automatizados GdUnit4. |

### 21.1 Separação de responsabilidades

- `CombatRules` calcula resultados das ações.
- `CombatResultApplier` aplica os resultados ao estado transitório do combate.
- `BondRules` controla formação, efeitos e dissolução dos vínculos.
- `ThermalRules` calcula variações térmicas, transições e sobrecarga.
- `CompoundRules` analisa combinações químicas e determina a composição.
- `AttackLearning` controla desbloqueio, aprendizado e substituição de ataques.
- `CreatureSync` sincroniza os resultados da batalha com as instâncias persistentes por UID.

O estado transitório de combate não deve sobrescrever atributos permanentes com bônus temporários de Misturas ou Compostos.

## 21.2. Fluxo de dados do combate

**Estado: Implementado**

O combate é organizado em componentes especializados, responsáveis por controlar o fluxo da batalha, interpretar as ações escolhidas e aplicar seus resultados às criaturas envolvidas.

Entre os componentes identificados estão:

- `CombatSceneManager`: coordena elementos relacionados à cena de combate.
- `CombatStateFactory`: participa da criação dos estados utilizados pelo controlador.
- `CombatControllerStates`: organiza os estados de controle do combate.
- `BattlePhaseMachine`: administra a progressão das fases da batalha.
- `CombatRules`: concentra regras utilizadas na resolução das ações.
- `CombatResultApplier`: aplica os resultados produzidos pelo combate.
- `CreatureSync`: sincroniza os dados das criaturas envolvidas.

O fluxo de combate é dividido em fases, que organizam a sequência de operações realizadas durante uma batalha:

1. `ENCOUNTER_START`: inicialização do encontro.
2. `SELECTING_ACTIONS`: seleção das ações.
3. `RESOLVING_ACTIONS`: resolução das ações selecionadas.
4. `END_OF_ROUND`: encerramento da rodada.
5. `COMBAT_OVER`: encerramento do combate.
6. `VICTORY`: estado de vitória.
7. `DEFEAT`: estado de derrota.

Essa organização permite separar a seleção das ações de sua resolução, além de estabelecer pontos específicos para a atualização dos dados das criaturas e para o encerramento do confronto.

## 21.3. Separação entre dados persistentes e temporários

**Estado: Implementado**

O sistema de combate diferencia os dados permanentes das criaturas dos valores temporários utilizados durante uma batalha.

Os dados persistentes incluem informações como nível, experiência, atributos individuais, ataques conhecidos e recursos da criatura. Esses dados precisam ser preservados após o encerramento do combate.

Já os dados temporários representam alterações que existem apenas durante a resolução de uma batalha, como bônus e modificadores transitórios.

O componente `CreatureSync` participa da sincronização das informações das criaturas por meio de seus identificadores únicos. Essa abordagem permite associar os resultados do combate às instâncias corretas, evitando que a atualização dependa exclusivamente da posição ocupada pela criatura na equipe.

Os bônus temporários não devem ser tratados como modificações permanentes dos atributos da instância. Ao encerrar o combate, o sistema precisa preservar os dados persistentes e descartar os efeitos que pertencem exclusivamente à batalha.

## 21.4. Serviços globais e comunicação entre sistemas

**Estado: Implementado**

O projeto utiliza serviços globais para disponibilizar funcionalidades compartilhadas entre diferentes cenas e componentes.

Entre eles estão:

- `GameSession`: responsável por manter informações relacionadas à sessão do jogador e integrar operações de persistência.
- `CombatSignal`: disponibiliza sinais utilizados para comunicar alterações e eventos relacionados ao combate e à equipe.

O uso de sinais permite que componentes independentes reajam a eventos relevantes sem exigir dependências diretas entre todos os sistemas envolvidos.

Essa abordagem é utilizada, por exemplo, na atualização dos seguidores após alterações na equipe e na comunicação entre componentes envolvidos no fluxo de combate.

## 21.5. Persistência e recuperação dos dados

**Estado: Implementado**

O sistema de salvamento utiliza arquivos no formato JSON, armazenados no diretório de dados do usuário do jogo.

O arquivo principal de salvamento utiliza o caminho:

`user://saves/slot_1.json`

Entre as informações persistidas estão:

- Equipe do jogador;
- Criaturas armazenadas;
- Vínculos entre dados e instâncias;
- Informações do jogador;
- Quantidade de moedas;
- Tempo de jogo;
- Insígnias obtidas;
- Inventário;
- NPCs derrotados;
- Posição e rotação do jogador;
- Informações relacionadas à fase atual.

O processo de escrita utiliza um arquivo temporário e mecanismos de backup, reduzindo o risco de perda de dados caso ocorra uma interrupção durante a gravação.

O sistema também realiza verificações dos dados recuperados e contempla a recuperação por meio de um arquivo de backup quando o salvamento principal apresenta problemas.

A retomada da posição do jogador utiliza um mecanismo de consumo único, evitando que a mesma informação de posicionamento seja reaplicada indevidamente em operações posteriores.

O recurso de salvamento automático está disponível, mas permanece desativado por padrão. Portanto, sua existência no código não significa que esteja necessariamente habilitado durante a execução normal do jogo.

---

## 22. Índice de sistemas e responsabilidades

| Sistema | Responsabilidade principal |
|---|---|
| `AlchemonFormulas` | Fórmulas de atributos, dano, iniciativa, temperatura e captura. |
| `AlchemonType` | Efetividade e identificação dos tipos. |
| `AlchemonGrowth` | XP, avanço de nível e atualização de atributos. |
| `AttackLearning` | Lista de ataques, desbloqueios, aprendizado e substituição. |
| `CombatRules` | Validação e resolução das ações de combate. |
| `CombatResultApplier` | Aplicação de dano, cura, captura, calor e XP. |
| `ThermalRules` | Aquecimento, resfriamento, transições e sobrecarga térmica. |
| `CompoundRules` | Classificação iônica/covalente e composição estequiométrica. |
| `BondRules` | Misturas, Compostos, transferência atual e liberação de parceiros. |
| `AlchemyStation` | Validação das seleções realizadas no PC. |
| `BattlePhaseMachine` | Controle das fases do combate. |
| `CombatStateFactory` | Criação do estado de batalha e aplicação de vínculos. |
| `BattleRewards` | Construção das recompensas após a batalha. |
| `CreatureSync` | Sincronização dos dados por UID. |
| `CreatureFactory` | Criação de instâncias, IV e personalidade. |
| `GameSession` | Novo jogo, cura, salvamento, carregamento e progresso. |
| `SaveGame` | Serialização, validação e persistência JSON. |
| `SceneManager` | Mudança de fase e retomada de posição. |
| `WildernessEncounter` | Encontros selvagens por tempo. |
| `NPC` | Diálogos, loja, cura e encontros com treinadores. |
| `PCStation` | Armazenamento e criação de vínculos. |

---

## 23. Testes e qualidade

O repositório contém testes automatizados GdUnit4 para regras de combate, crescimento, captura, persistência, vínculos e outros sistemas.

A cobertura automatizada não substitui a verificação integrada das cenas. Os fluxos que dependem de física, entrada do jogador, HUD, animações, sinais e troca entre exploração e combate ainda precisam de execução manual no Godot.

### 23.1 Critérios de validação

- execução dos testes automatizados;
- verificação de encontros e transições de cena;
- execução de combate completo;
- teste de captura e preservação da instância;
- formação, uso e dissolução de Misturas e Compostos;
- aquecimento, transições térmicas, cisão e Sobrecarga;
- aprendizado e substituição de ataques;
- salvamento e carregamento de equipe, inventário e posição.
- Executar os fluxos manuais de integração no Godot.
- Medir FPS, carregamento, RAM e VRAM em builds de distribuição.
- Registrar versão do engine, sistema operacional, hardware, commit e data dos testes.
- Separar claramente testes automatizados, testes funcionais manuais e testes de desempenho.
