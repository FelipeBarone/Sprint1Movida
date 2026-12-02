# Challenge Motiva 2026.2 - Sprint 1

## Identificação da Equipe
| Integrante | RM |
| :--- | :--- |
| `Felipe Barone Morales` | `Rm574357` |
| `Thiago Simões` | `Rm576405` |
| `Rafael de almeida irineu` | `Rm574613` |

---

Disclaimer: A utilização de IA do Gemini foi para criar uma versão desse texto bruto em markdown, fluxogramas e utilizamos o site https://mermaid.live/ para criar fluxogramas. E auxílio para ter um norte nos planos da próxima sprint.

## Descrição do Problema e Contexto do Desafio

A **Motiva** opera infraestruturas rodoviárias que dependem de equipamentos tecnológicos críticos para garantir a segurança viária, a fluidez do tráfego e a continuidade dos serviços. Embora esses ativos gerem continuamente telemetria, logs de funcionamento, alarmes e registros de manutenção, essas informações costumam estar dispersas em diferentes sistemas e planilhas.

Essa fragmentação dificulta distinguir alarmes isolados sem risco imediato de sinais silenciosos de degradação capazes de comprometer operações essenciais. Diante desse cenário, este projeto busca responder à pergunta central do desafio:

> **Como transformar dados de condição de ativos rodoviários em decisões de manutenção preditiva, rastreáveis e orientadas por risco, por meio de um Centro Inteligente de Monitoramento de Ativos (CMA)?**

---

## Frente 1 — Contexto e Problema

**Aprofundamento escolhido: Opção A — Análise de equipamentos rodoviários.**

### Principais equipamentos tecnológicos e contribuições para a segurança viária

A segurança nas rodovias depende da integração entre medidas individuais adotadas nos veículos (visão micro) e a infraestrutura inteligente gerida pelas concessionárias (visão macro). No âmbito veicular, destacam-se sistemas eletrônicos embarcados que reduzem acidentes em situações críticas:

* **EBS (*Electronic Braking System*):** Utiliza sinais eletrônicos e sensores para controlar a frenagem de forma mais rápida e equilibrada do que os sistemas pneumáticos ou mecânicos tradicionais, acionando as válvulas de freio com maior precisão.
* **ABS (*Anti-lock Braking System*):** Recurso de segurança que impede o travamento das rodas durante frenagens bruscas ou em pisos escorregadios, mantendo a dirigibilidade para que o motorista consiga desviar de obstáculos.

Em complementaridade, na visão macro da operação rodoviária, as concessionárias utilizam sistemas eletrônicos de monitoramento, coleta de dados e socorro ao longo da malha viária. Sem manutenção adequada, esses ativos podem apresentar falhas que comprometem diretamente a operação:

#### 1. CFTV (Circuito Fechado de Televisão)
* **Função e tipos:** Câmeras que captam e gravam imagens para monitoramento local ou remoto da via. Os modelos *bullet* são mais comuns em ambientes externos expostos ao tempo, enquanto as câmeras *dome* (arredondadas) são mais utilizadas em áreas cobertas.
* **Principais falhas e riscos:** Câmeras conectadas via IP ou redes Wi-Fi sem proteção adequada estão sujeitas a invasões e acesso não autorizado por terceiros, além de falhas de comunicação e perda de imagem.
* **Impactos da indisponibilidade:** Vazamento de dados operacionais e pontos cegos no monitoramento, atrasando a detecção de acidentes, paradas na pista ou incidentes de segurança.

#### 2. PMV (Painéis de Mensagens Variáveis)
* **Função e tipos:** Letreiros eletrônicos luminosos (geralmente em LED) reprogramáveis em tempo real para exibir alertas sobre acidentes, obras, desvios e condições climáticas. Dividem-se em:
  * **PMV Fixo:** Instalado em estruturas permanentes na rodovia e integrado ao Centro de Controle Operacional (CCO).
  * **PMV Móvel:** Montado em carretas com baterias e painéis solares para obras, desvios ou emergências temporárias.
  * **PMV Portátil:** Instalado em veículos operacionais, alimentado por baterias 12V ou pelo próprio veículo e controlado via USB ou controles dedicados.
* **Principais falhas e riscos:** Descalibração de brilho (excesso de luminosidade que ofusca motoristas à noite), queima de módulos de LED e vulnerabilidades de segurança que podem permitir a adulteração indevida das mensagens exibidas.
* **Impactos da indisponibilidade:** Desinformação dos condutores, risco de ofuscamento visual ou indução ao erro por mensagens falsas em via pública.

#### 3. SAT (Sistema de Análise de Tráfego)
* **Função e componentes:** Conjunto de sensores instalados na pista para coletar dados de tráfego em tempo real, permitindo analisar séries históricas de fluxo, volume, classificação de veículos (leves, pesados e motos), velocidade média, densidade e espaçamento entre veículos. É composto por:
  * **Laços indutivos:** Detectam a massa metálica dos veículos por indução eletromagnética.
  * **Sensores piezoelétricos:** Convertem pressão, força ou vibração mecânica em sinais elétricos.
  * **Placas de captura e servidores:** Processam os sinais via software e armazenam os registros em bancos de dados no datacenter da concessionária.
* **Principais falhas e riscos:** Rompimento de cabos pelo desgaste do asfalto, interferência eletromagnética, falhas nos sensores de peso, sujeira ou umidade em componentes óticos, desalinhamento e queda de enlace de rede.
* **Impactos da indisponibilidade:** Perda de visibilidade do trecho (*status off-line*) ou envio de dados distorcidos, levando a classificações incorretas e decisões equivocadas na operação, como liberação indevida de acostamento ou reversão de faixas.

#### 4. SCA (Subsistema de Controle Ambiental)
* **Função e sensores:** Estações meteorológicas instaladas ao longo da rodovia para monitorar condições climáticas que afetam a segurança viária, integrando o Sistema Inteligente de Transporte (ITS) e enviando dados diretamente ao CCO. Seus principais sensores monitoram:
  * **Visibilidade:** Sensores óticos que medem o alcance visual da pista para detectar neblina densa, fumaça ou poeira.
  * **Pluviosidade:** Pluviômetros que registram a frequência, intensidade e volume de chuvas por trecho.
  * **Ventos:** Anemômetros que aferem velocidade e direção das rajadas de vento.
  * **Temperatura e umidade:** Termohigrômetros que monitoram a temperatura ambiente e a umidade relativa do ar.
* **Principais falhas e riscos:** Desgaste dos sensores, falhas nos sistemas de pressurização ou controle térmico e exposição a eventos climáticos extremos.
* **Impactos da indisponibilidade:** Leituras lentas, imprecisas ou ausentes, impedindo o alerta antecipado de pistas escorregadias, baixa visibilidade ou riscos ambientais.

#### 5. Callbox (Dispositivos de Comunicação de Emergência)
* **Função e conectividade:** Terminais instalados ao longo das rodovias (geralmente a cada 1 km) que permitem aos motoristas solicitar socorro ou informações diretamente ao CCO em situações de emergência. Operam por múltiplas modalidades de rede, como fibra óptica, Ethernet, rádio, Wi-Fi, rede celular ou VoIP/SIP.
* **Principais falhas e riscos:** Vandalismo, exposição física às intempéries, desligamento de pontos de energia/rede e vulnerabilidades de acesso.
* **Impactos da indisponibilidade:** Falha na comunicação direta e atraso no envio de socorro mecânico ou médico em trechos críticos ou sem cobertura de telefonia móvel.

### Tipos de manutenção e relação com os ativos rodoviários

Na gestão de infraestrutura, a manutenção divide-se em três abordagens complementares:

* **Manutenção Preventiva:** Revisão programada em intervalos regulares de tempo, independentemente do estado atual do ativo, visando impedir a ocorrência de falhas (ex.: limpeza, calibração e troca periódica de componentes no fim da vida útil).
* **Manutenção Preditiva:** Monitoramento contínuo da condição real do equipamento por meio de sensores e medições constantes, identificando sinais de desgaste antes que a quebra ocorra.
* **Manutenção Corretiva:** Intervenção reativa realizada após a ocorrência de uma falha ou comprometimento do serviço. Geralmente apresenta os maiores custos financeiros e operacionais devido ao caráter emergencial e à indisponibilidade gerada.

Essa mesma lógica reflete-se no papel dos equipamentos dentro da operação rodoviária:

* **Atuação Preditiva (SCA e SAT):** Ao monitorar continuamente o clima e o fluxo de veículos, esses sistemas permitem antecipar riscos ambientais, sobrecarga na pista e formação de congestionamentos.
* **Atuação Preventiva (CFTV e PMV):** Permitem identificar obstruções na via e alertar os motoristas em tempo real, prevenindo acidentes de forma imediata.
* **Atuação Corretiva (CFTV, PMV e Callbox):** Quando um incidente já ocorreu, possibilitam a comunicação de emergência, a visualização da ocorrência e a sinalização rápida do trecho para atendimento urgente.

Contudo, assim como esses equipamentos previnem e remediam problemas na pista, eles próprios estão sujeitos a desgastes e falhas técnicas. Embora a infraestrutura rodoviária utilize tecnologias avançadas, ela não é infalível — o que justifica o investimento contínuo em monitoramento inteligente para aplicar a manutenção preditiva também aos próprios ativos.

---

## Frente 2 — Base Técnica e Organização dos Dados

**Aprofundamento escolhido: Opção B — Algoritmo de classificação.**

### Cadastro e organização dos dados

Para acompanhar as condições dos equipamentos rodoviários, o CMA deverá reunir dados técnicos, registros de funcionamento, alarmes e históricos de manutenção. A organização dessas informações permitirá identificar problemas, consultar ocorrências anteriores e acompanhar a evolução de cada ativo.

A apresentação oficial do Challenge (Motiva e FIAP, 2026, slides 14 e 15) estabelece a necessidade de consolidar os dados, identificar anomalias, calcular um índice de saúde e preservar o histórico das decisões.

| Atributo | Descrição |
| :--- | :--- |
| **ID** | Identificação única do equipamento |
| **Tipo** | CFTV, PMV, SAT, SCA ou Callbox |
| **Localização** | Rodovia, quilômetro e coordenadas geográficas |
| **Estado operacional** | Funcionando, degradado, indisponível ou desconhecido |
| **Disponibilidade** | Percentual do tempo em que o equipamento esteve disponível |
| **Desempenho funcional** | Percentual de testes funcionais aprovados |
| **Alarmes** | Tipo, quantidade, gravidade e horário das ocorrências |
| **Histórico de manutenção** | Inspeções, reparos e intervenções anteriores |
| **Próxima revisão** | Data prevista para a próxima manutenção periódica |
| **Criticidade operacional** | Importância do ativo para a segurança e continuidade da operação |
| **Índice de saúde (IS)** | Indicador de condição de 0 a 100 |
| **Data e hora** | Momento da coleta ou análise |
| **Origem dos dados** | Sistema, sensor, inspeção ou simulação responsável pelo registro |

O cadastro de cada equipamento será relacionado aos seus registros de funcionamento, alarmes e manutenções pelo **ID do ativo**. Assim, novas ocorrências poderão ser adicionadas sem apagar o histórico anterior.

### Estruturas de dados

Para o processamento inicial, propõe-se a utilização de **listas** e **dicionários** em Python. As listas poderão armazenar conjuntos de registros, enquanto os dicionários permitirão associar atributos e valores a cada equipamento. Um dicionário indexado pelo ID do ativo também facilitará consultas diretas.

Para armazenar os dados de forma permanente, sugere-se o **SQLite**, por ser um banco de dados leve que não exige um servidor separado. O cadastro, os registros operacionais, as ocorrências e os diagnósticos poderão ser mantidos em tabelas relacionadas pelo identificador do equipamento. Essa escolha é adequada ao protótipo, mas deverá ser alinhada às tecnologias adotadas pelo restante do projeto.

### Algoritmos de busca e ordenação

A busca sequencial poderá ser utilizada para percorrer uma lista até localizar o equipamento desejado. Quando os ativos estiverem organizados em um dicionário indexado pelo ID, será possível consultar diretamente o registro correspondente.

A ordenação permitirá organizar os equipamentos pelo índice de saúde, do menor para o maior, utilizando a função `sorted()` do Python. Os equipamentos sem avaliação deverão ser separados para verificação dos dados. A ordenação final por prioridade de manutenção será definida na Frente 3, considerando também o risco e a criticidade operacional, e não somente o IS.

### Estruturas condicionais, repetições e funções

O processamento dos registros utilizará estruturas condicionais (`if`, `elif` e `else`) para verificar as condições dos ativos, estruturas de repetição (`for`) para percorrer os equipamentos e operadores lógicos (`and`, `or`) para combinar critérios de decisão.

O sistema também poderá ser dividido em funções com responsabilidades específicas:

| Função prevista | Responsabilidade |
| :--- | :--- |
| `validar_dados()` | Verificar informações ausentes, inconsistentes e duplicadas |
| `buscar_equipamento()` | Localizar o ativo pelo identificador |
| `calcular_indice_saude()` | Calcular o índice de saúde com dados válidos |
| `classificar_equipamento()` | Aplicar as regras de classificação |
| `registrar_diagnostico()` | Armazenar o resultado e a justificativa no histórico |

Essa divisão facilita a compreensão do algoritmo e permite testar cada etapa separadamente na Sprint 2. Também será possível contar os ativos de cada classificação e calcular a média de saúde dos equipamentos avaliados, sem incluir registros sem avaliação.

### Aprofundamento — Opção B: Algoritmo de classificação

O algoritmo terá como objetivo transformar os dados operacionais em uma classificação que represente a condição do equipamento. Serão utilizadas três condições principais: **Normal**, **Atenção** e **Crítica**. Quando não houver dados suficientes e nenhuma falha grave estiver confirmada, o sistema retornará o estado **Sem avaliação**.

A proposta combina o índice de saúde com informações sobre falhas, sinais de degradação e revisões vencidas. Dessa forma, uma pontuação elevada não será suficiente para considerar um equipamento saudável quando existir uma falha que comprometa sua função essencial.

#### Variáveis utilizadas e definição do Índice de Saúde (IS)

| Variável | Descrição |
| :--- | :--- |
| `disponibilidade` (`D`) | Percentual do tempo disponível em relação ao tempo previsto de operação |
| `desempenho` (`F`) | Percentual de testes funcionais aprovados |
| `alarmes` | Registros de alarmes leves, moderados e graves |
| `condicao_alarmes` (`A`) | Pontuação de 0 a 100 associada aos alarmes |
| `indisponibilidade_confirmada` | Indica que a indisponibilidade do equipamento foi confirmada |
| `falha_grave` | Indica falha confirmada que compromete uma função essencial ou a segurança |
| `dados_validos` | Indica se os dados são suficientes e consistentes para avaliação |
| `degradacao_severa` | Indica sinais intensos de deterioração, conforme critérios técnicos do ativo |
| `desgaste_moderado` | Indica alterações de funcionamento que justificam inspeção |
| `alertas_relevantes` | Indica alertas recorrentes ou relevantes para a função do ativo |
| `revisao_vencida` | Indica que a data prevista de revisão foi ultrapassada |
| `indice_saude` (`IS`) | Indicador numérico da condição do equipamento, de 0 a 100 |
| `classificacao` | Resultado produzido pelo algoritmo |

Como proposta inicial para apoiar a classificação, o **Índice de Saúde (IS)** poderá ser calculado por uma média ponderada:

$$\text{IS} = (D \times 0,40) + (F \times 0,35) + (A \times 0,25)$$

Onde:
* $D = \left(\frac{\text{tempo disponível}}{\text{tempo previsto}}\right) \times 100$
* $F = \left(\frac{\text{testes aprovados}}{\text{total de testes}}\right) \times 100$
* $A = \max(0,\ 100 - 10 \times (L + 2M + 3G))$

$L$, $M$ e $G$ representam as quantidades de alarmes leves, moderados e graves, respectivamente. O cálculo de $A$ considera a gravidade dos alarmes e não permite resultados negativos. Inicialmente, propõe-se uma janela de análise de sete dias, com remoção de duplicidades e validação dos denominadores e intervalos de valores. Ausência de dados não equivale a ausência de alarmes.

A disponibilidade possui o maior peso por sua relação com a continuidade operacional. O desempenho avalia se o equipamento cumpre sua função, enquanto os alarmes complementam a análise com sinais de problemas.

> **Nota metodológica:** Os pesos, as penalidades e os limites de classificação são hipóteses iniciais para o protótipo, não critérios oficiais da Motiva. O IS estima a condição do equipamento e não representa uma probabilidade estatística de falha. Os critérios específicos de degradação, desgaste e alertas deverão ser calibrados conforme o tipo de equipamento e seus limites técnicos na Sprint 2.

#### Regras de diagnóstico e classificação

As condições serão verificadas hierarquicamente na ordem apresentada abaixo, evitando que alarmes isolados sem risco gerem falsos positivos enquanto sinais silenciosos passam despercebidos. Quando uma regra for atendida, o sistema registrará o resultado correspondente e encerrará a classificação daquele equipamento:

| Ordem | Condição identificada | Classificação | Ação recomendada |
| :---: | :--- | :--- | :--- |
| **1** | Indisponibilidade ou falha grave confirmada | **Crítica** | Acionar reparo prioritário |
| **2** | Dados insuficientes ou inválidos | **Sem avaliação** | Verificar dados e comunicação |
| **3** | Degradação severa ou IS menor que 50 | **Crítica** | Programar manutenção prioritária |
| **4** | IS menor que 80, desgaste moderado, alertas relevantes ou revisão vencida | **Atenção** | Recomendar inspeção |
| **5** | Nenhuma das condições anteriores | **Normal** | Manter monitoramento |

A primeira regra prevalece sobre as demais, pois falhas confirmadas podem comprometer a segurança ou a operação. A falta de comunicação, quando não comprova uma indisponibilidade real, resulta em verificação dos dados, evitando diagnósticos incorretos. A ordenação final da fila de atendimento combinará essa classificação com os critérios de risco e criticidade operacional definidos na Frente 3.

#### Fluxograma do algoritmo

![Algoritmo de Classificação de Ativos](diagrama/algoritmo-ativos.png)

O fluxo lógico de decisão segue a sequência hierárquica:

1. **Recebimento de dados:** Coleta os indicadores de disponibilidade, desempenho, alarmes e manutenção do ativo.
2. **Verificação crítica imediata:** Avalia se o equipamento está online e sem falhas graves confirmadas. Caso negativo, atribui **Classificação Crítica** e aciona reparo prioritário.
3. **Validação de integridade:** Caso não haja falha grave confirmada, verifica se os dados são válidos e suficientes. Se forem insuficientes, retorna **Sem avaliação** para verificação de dados e comunicação.
4. **Cálculo e avaliação de degradação:** Com dados válidos, calcula o Índice de Saúde (`IS`) e verifica se há degradação severa ou `IS < 50` (resultando em **Classificação Crítica** com manutenção prioritária).
5. **Avaliação preventiva:** Caso contrário, verifica se há desgaste moderado, alertas relevantes, revisão vencida ou `IS < 80` (resultando em **Atenção** com recomendação de inspeção).
6. **Normalidade e registro:** Se nenhuma condição de risco for identificada, classifica o ativo como **Normal**. Ao final, o resultado, o motivo, a origem dos dados, as variáveis utilizadas e a versão das regras são gravados no histórico para rastreabilidade.

#### Resultados esperados (Cenários simulados)

A tabela apresenta cenários simulados para demonstrar o comportamento esperado do algoritmo (valores ilustrativos que não representam registros reais da Motiva):

| Equipamento | Dados válidos | IS | Condição observada | Classificação | Ação recomendada |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **CFTV-001** | Sim | 95 | Nenhuma condição de alerta | Normal | Monitorar |
| **PMV-001** | Sim | 79 | Desgaste moderado | Atenção | Inspecionar |
| **SAT-001** | Sim | 35 | Índice abaixo de 50 | Crítica | Programar manutenção prioritária |
| **CALLBOX-001** | Sim | — | Falha de comunicação de emergência confirmada | Crítica | Acionar reparo prioritário |
| **SCA-001** | Não | — | Dados insuficientes, sem falha grave confirmada | Sem avaliação | Verificar dados e comunicação |
| **CFTV-002** | Sim | 92 | Revisão vencida | Atenção | Inspecionar |
| **PMV-002** | Sim | 65 | Degradação severa identificada | Crítica | Programar manutenção prioritária |

* **Exemplo de cálculo (`PMV-001`):** Considerando disponibilidade $D = 90$, desempenho $F = 80$ e dois alarmes moderados ($M = 2$) no período, a pontuação de alarmes será $A = 100 - 10 \times (0 + 2(2) + 0) = 60$. Aplicando a fórmula proposta: $\text{IS} = (90 \times 0,40) + (80 \times 0,35) + (60 \times 0,25) = 36 + 28 + 15 = 79$, classificando o ativo em **Atenção**.
* **Prioridade de falha grave (`CALLBOX-001`):** Demonstra que uma falha grave confirmada tem precedência sobre o cálculo numérico do índice.
* **Controle preventivo (`CFTV-002`):** Mostra que um índice elevado (`92`) não elimina a necessidade de inspeção quando a revisão periódica está vencida.

---

## Frente 3 — Arquitetura e Inteligência de Decisão

**Aprofundamento escolhido: Opção C — Arquitetura da solução.**

### Arquitetura da Solução (CMA)

O CMA deve reunir informações de diferentes fontes da operação rodoviária — telemetria dos equipamentos em campo, logs de alarmes, registros de comunicação e planilhas/sistemas de histórico de manutenção —, centralizar os cadastros por ID e manter o histórico de eventos para rastreabilidade. Para evitar que a equipe de manutenção trate todos os alertas com o mesmo peso, o sistema combina a classificação hierárquica da Frente 2 com a magnitude da falha e o risco operacional.

A arquitetura do **Centro Inteligente de Monitoramento de Ativos (CMA)** foi projetada em cinco camadas desacopladas:

![Diagrama da Arquitetura do CMA](diagrama/arquitetura-cma.png)

#### Componentes e responsabilidades

| Componente / Camada | Responsabilidade Principal | Entradas | Saídas |
| :--- | :--- | :--- | :--- |
| **Fontes de Campo e Legado** | Gerar eventos operacionais dos equipamentos rodoviários (CFTV, PMV, SAT, SCA e Callbox) e fornecer o histórico de intervenções anteriores. | Telemetria bruta, status de conexão, logs de falhas e planilhas antigas. | Registros brutos heterogêneos. |
| **Coletor e Padronizador** | Centralizar os dados dispersos, validar campos obrigatórios, remover duplicidades e uniformizar formatos de data e identificadores. | Registros brutos de múltiplos sistemas. | Registros limpos e padronizados. |
| **Base Unificada do CMA** | Armazenar e indexar o cadastro fixo dos ativos (localização, tipo e criticidade) e o histórico dinâmico de alarmes e inspeções. | Registros padronizados e retornos de manutenção. | Estruturas de dados organizadas para consulta rápida. |
| **Motor de Processamento Analítico** | Calcular métricas de desgaste, filtrar alarmes isolados sem risco imediato e projetar a queda de desempenho ao longo do tempo. | Histórico temporal de operação e alarmes. | **Índice de Saúde (0–100)** e taxa de degradação. |
| **Motor de Diagnóstico e Decisão** | Cruzar a saúde atual e a tendência de falha com a criticidade operacional do equipamento na rodovia para definir prioridades. | Índice de Saúde, tendência e criticidade do ativo. | Classificação de estado e **ação recomendada** rastreável. |
| **Painel Operacional** | Exibir visualmente a situação da malha rodoviária para apoiar a tomada de decisão das equipes de engenharia e manutenção. | Diagnósticos, rankings de risco e séries históricas. | Alertas priorizados, gráficos de tendência e mapa de ativos. |

#### Fluxo de informação e transformação dos dados

O ciclo de vida da informação dentro do CMA ocorre em cinco etapas sequenciais:

1. **Recebimento e Ingestão de Dados:** Os dados provenientes dos cinco grupos de ativos rodoviários (CFTV, PMV, SAT, SCA e Callbox) e das bases legadas de manutenção são capturados de forma centralizada. Nesta etapa, o coletor verifica a integridade das informações — como identificador do ativo, carimbo de data e hora (*timestamp*), código de alarme, status de comunicação e tempo de atividade — descartando registros corrompidos ou incompletos antes do armazenamento.
2. **Organização e Estruturação:** Após a validação, os dados são divididos em duas estruturas lógicas na Base Unificada do CMA: o **Cadastro Mestre** (atributos pouco mutáveis, como ID, tipo de equipamento, rodovia, quilômetro e nível de criticidade operacional) e o **Histórico Operacional** (séries temporais de alarmes, medições de condição e ordens de serviço). Os registros são indexados por identificador e ordenados cronologicamente para permitir consultas ágeis e rastreabilidade completa.
3. **Processamento e Cálculo de Indicadores:** Algoritmos analíticos percorrem o histórico recente de cada equipamento para transformar eventos brutos em indicadores objetivos. Inicialmente, aplica-se uma filtragem para diferenciar picos momentâneos (ruído operacional) de falhas recorrentes. Em seguida, uma função matemática calcula o **Índice de Saúde (escala de 0 a 100)** ponderando falhas recentes, tempo sem manutenção e estabilidade. Paralelamente, modelos de **regressão linear simples** avaliam a inclinação desse índice ao longo do tempo para detectar degradações silenciosas.
4. **Diagnóstico e Geração de Recomendações:** O motor de decisão aplica regras condicionais que cruzam o **Índice de Saúde atual**, a **tendência de degradação** e a **criticidade operacional do ativo** (por exemplo, um Callbox em trecho sem cobertura celular ou um PMV posicionado antes de um trecho de serra possuem maior criticidade). Com base nessa matriz, o ativo é classificado em **Normal**, **Atenção** ou **Crítico**, gerando uma recomendação rastreável: *Monitorar continuamente*, *Agendar inspeção técnica*, *Programar manutenção preventiva* ou *Priorizar atendimento corretivo imediato*.
5. **Apresentação e Retroalimentação:** Os diagnósticos e a fila priorizada são enviados ao **Painel Operacional**, onde os gestores acompanham o mapa de ativos, comparam os índices de saúde por trecho e analisam gráficos de tendência. Sempre que uma equipe conclui uma intervenção em campo, o registro do atendimento retorna à Base Unificada do CMA, atualizando o histórico e recalculando o Índice de Saúde do equipamento.

#### Justificativa das decisões arquiteturais

A adoção dessa arquitetura em camadas resolve diretamente o problema da fragmentação operacional ao unificar dados heterogêneos antes da etapa de análise. Ao separar a regra de cálculo de saúde da regra de priorização por criticidade, o CMA garante rastreabilidade — permitindo auditar exatamente quais eventos e pesos motivaram cada alerta — e substitui a atuação reativa a falhas por um modelo preditivo orientado ao impacto real na segurança e fluidez da rodovia.

### Proposta do Painel Operacional

O painel do CMA tem a função de traduzir diagnósticos técnicos em visualizações rápidas para apoiar a tomada de decisão dos gestores e da coordenação de manutenção:

* **Indicadores de Topo (Cards Resumo):** Exibição consolidada do total de ativos monitorados e da distribuição por estado (**Crítico**, **Atenção**, **Normal** e **Sem avaliação**).
* **Fila Priorizada de Ativos:** Cards individuais para cada equipamento ordenados automaticamente por prioridade de risco e criticidade operacional, destacando o ID, o Índice de Saúde (`IS`), o motivo do diagnóstico e a ação recomendada.
* **Visualização Geográfica:** Mapa interativo da rodovia exibindo a localização exata (quilômetro e coordenadas) de cada ativo monitorado com código de cores correspondente à sua situação atual.
* **Comparação e Tendências:** Gráficos comparativos dos índices de saúde por tipo de equipamento/trecho e curvas de evolução temporal para acompanhar a degradação de ativos específicos.

### Papel da Análise Computacional e da Inteligência Artificial

Na solução proposta, a análise computacional e os fundamentos de Inteligência Artificial atuam em duas frentes complementares:

1. **Diagnóstico Determinístico e Rastreável:** Uso de estruturas de dados indexadas, algoritmos de ordenação e regras condicionais hierárquicas para filtrar ruídos operacionais, calcular o Índice de Saúde e justificar cada recomendação de forma auditável.
2. **Análise Preditiva de Tendências:** Aplicação de **regressão linear simples** sobre a série temporal do Índice de Saúde de cada equipamento, permitindo identificar tendências negativas (queda gradual de desempenho) e antecipar manutenções antes que o ativo atinja o estado crítico.

## Plano para a Sprint 02

Na próxima etapa, o foco passará da concepção documental para o desenvolvimento funcional do protótipo do CMA, seguindo a sequência abaixo:

| Etapa | Funcionalidade a Desenvolver | Descrição Técnica | Tecnologias Previstas |
| :---: | :--- | :--- | :--- |
| **1** | **Base de Dados e Massa Simulada** | Criação do esquema relacional e geração de datasets simulados realistas (CFTV, PMV, SAT, SCA e Callbox) cobrindo cenários normais, de degradação e críticos. | Python (`csv`, `json`, `datetime`), SQLite (`sqlite3`) |
| **2** | **Módulo de Validação e Cálculo de IS** | Implementação das funções `validar_dados()` e `calcular_indice_saude()`, com tratamento de inconsistências e remoção de alarmes duplicados. | Python (estruturas de dados, funções modulares) |
| **3** | **Motor de Classificação e Priorização** | Implementação da árvore de decisão hierárquica (`classificar_equipamento()`), cruzamento com criticidade operacional e registro auditável de diagnósticos. | Python (`sorted()`, lógica condicional) |
| **4** | **Análise de Tendência Preditiva** | Implementação do cálculo de inclinação da série histórica do IS por regressão linear simples para alertar degradação silenciosa. | Python (`numpy` / `scikit-learn` ou estatística nativa) |
| **5** | **Painel Operacional (Dashboard)** | Construção da interface visual com cards de resumo, lista ordenada por prioridade, gráficos de saúde/tendência e visualização da malha. | Python (`Streamlit` ou `CustomTkinter` + `Matplotlib`/`Plotly`) |


## Referências

* **MOTIVA; FIAP.** Inovação Aberta FIAP — Challenge 2026.2: Ciência da Computação. Apresentação oficial, 2026. Slides 7 e 13 a 16.
* **IBM.** O que é monitoramento de condição (CM)? Disponível em: https://www.ibm.com/br-pt/think/topics/condition-monitoring
* **PYTHON SOFTWARE FOUNDATION.** Estruturas de dados. Disponível em: https://docs.python.org/pt-br/3/tutorial/datastructures.html
* **PYTHON SOFTWARE FOUNDATION.** Mais ferramentas de controle de fluxo. Disponível em: https://docs.python.org/pt-br/3/tutorial/controlflow.html
* **PYTHON SOFTWARE FOUNDATION.** Técnicas de ordenação. Disponível em: https://docs.python.org/pt-br/3/howto/sorting.html
* **PYTHON SOFTWARE FOUNDATION.** `sqlite3` — Interface para bancos de dados SQLite. Disponível em: https://docs.python.org/pt-br/3/library/sqlite3.html
* **SCA** https://www.gov.br/dnit/pt-br/assuntos/planejamento-e-pesquisa/meio-ambiente/regularizacao-ambiental/regularizacao-ambiental
* **SAT** https://teknasolucoes.com.br/produtos/sat.php
* **CFTV** https://www.tp-link.com/br/blog/2969/sistema-cftv-o-que-%C3%A9-como-funciona-e-principais-componentes/
