# CMA — Centro Inteligente de Monitoramento de Ativos Rodoviários

Challenge 2026 — Motiva + FIAP | Sprint 1 — Pesquisa e proposta técnica

## Identificação

| Integrante | RM |
| --- | --- |
| William da Silva Pereira | rm576144 |

## 1. Contexto e objetivo

A operação rodoviária depende de equipamentos que monitoram o trânsito, informam motoristas e apoiam atendimentos de emergência. O desafio da Motiva é transformar registros dispersos em informações úteis para a manutenção.

Nem sempre o equipamento com mais alarmes é o mais urgente. Um painel ainda operacional, por exemplo, pode apresentar sinais de degradação em um trecho sem outra forma de comunicação com os motoristas. Por isso, o CMA deve combinar a condição técnica, a criticidade operacional e o histórico para recomendar prioridades de manutenção.

O objetivo principal do projeto é antecipar falhas, manter as manutenções em dia e evitar que os equipamentos percam sua função. A ordem de objetivos definida para o CMA é:

1. Prever falhas e antecipar intervenções.
2. Facilitar o trabalho dos responsáveis pela manutenção.
3. Centralizar as informações operacionais.
4. Contribuir para a segurança rodoviária.
5. Reduzir custos de manutenção.

A predição foi priorizada porque atua na origem de vários desses problemas: permite preparar a manutenção antes da indisponibilidade, organizar os atendimentos e reduzir intervenções emergenciais. A segurança permanece uma restrição das decisões, independentemente da ordem dos objetivos.

Nesta Sprint, são definidos os dados, as regras e a arquitetura. Os exemplos são simulados, e os parâmetros são hipóteses do projeto, não critérios oficiais da Motiva.

## 2. Frente 1 — Contexto e problema

### 2.1 Equipamentos rodoviários (opção A)

A ANTT apresenta categorias de equipamentos utilizados na operação de rodovias, como câmeras, painéis de mensagens e sensores de tráfego e de condições meteorológicas [1, 2]. O enunciado também inclui os dispositivos de comunicação de emergência. A tabela relaciona esses equipamentos a possíveis falhas e dados que ajudariam a identificá-las.

| Equipamento | Função | Possíveis falhas | Dados para monitoramento | Impacto da falha |
| --- | --- | --- | --- | --- |
| CFTV (Circuito Fechado de Televisão) | Acompanhar o trânsito e identificar ocorrências. | Imagem congelada, falha de rede, câmera obstruída. | Disponibilidade do vídeo, taxa de quadros, perda de pacotes e reinicializações. | Dificuldade de identificar acidentes e congestionamentos. |
| PMV (Painel de Mensagens Variáveis) | Informar motoristas sobre acidentes, obras e condições da via. | LEDs defeituosos, mensagem incorreta, superaquecimento. | Temperatura, confirmação de mensagem, módulos funcionais e alarmes. | Motoristas podem deixar de receber avisos importantes. |
| SAT (Sistema de Análise de Tráfego) | Medir o fluxo e a velocidade dos veículos. | Sensor descalibrado, leitura incorreta ou perda de comunicação. | Amostras válidas, erros de comunicação e comparação com medições de referência. | Dados de tráfego incompletos ou incorretos. |
| SCA (Estação meteorológica, conforme o enunciado) | Acompanhar as condições ambientais da rodovia. | Sensor descalibrado, bateria descarregada, leituras congeladas. | Temperatura, chuva, umidade, tensão e qualidade das amostras. | Dificuldade de identificar condições climáticas adversas. |
| Callbox | Permitir que usuários solicitem atendimento de emergência. | Microfone defeituoso, falha de rede ou alimentação. | Testes de chamada, tensão e falhas de comunicação. | Dificuldade de solicitar socorro em trechos isolados. |

As falhas e métricas da tabela são propostas para o monitoramento, não especificações de modelos utilizados pela Motiva. A disponibilidade desses dados depende dos equipamentos e das interfaces de integração.

### 2.2 Tipos de manutenção

| Tipo | Como funciona | Exemplo |
| --- | --- | --- |
| Corretiva | O reparo ocorre depois que o defeito é identificado. | Trocar a fonte de um PMV que parou de funcionar. |
| Preventiva | A intervenção é planejada por tempo de uso ou calendário. | Limpar e inspecionar câmeras periodicamente. |
| Preditiva | Os dados de condição são analisados para antecipar possíveis problemas. | Investigar uma câmera que apresenta aumento de erros e reinicializações. |

As três estratégias podem coexistir [3]. O monitoramento contínuo ajuda a identificar degradações entre inspeções e planejar intervenções antes da perda de função. A ausência de alarmes não indica normalidade quando o equipamento deixou de enviar dados. Uma interrupção inesperada da comunicação deve gerar um alerta, mesmo que ainda não seja possível identificar sua causa.

## 3. Frente 2 — Base técnica e organização dos dados

### 3.1 Estrutura dos registros (opção A)

O cadastro e o histórico ficam separados para evitar repetir os dados do equipamento a cada leitura. O ID do ativo relaciona os registros.

| Registro | Principais informações |
| --- | --- |
| Ativo | ID, tipo, fabricante/modelo, rodovia, km, sentido, latitude, longitude, criticidade, redundância e intervalo esperado de comunicação. |
| Medição | ID da medição e do ativo, data e hora, métrica, valor, unidade, qualidade e origem. |
| Alarme | ID do alarme e do ativo, código, severidade, início, fim e estado. |
| Manutenção | ID da intervenção e do ativo, janela planejada (início e fim), datas reais, tipo, descrição e resultado. |
| Avaliação | ID da avaliação e do ativo, data, saúde, condição, estado da comunicação, risco, prioridade, motivos e versão da regra. |

![Modelo lógico dos dados](diagramas/modelo-dados.png)

O estado operacional vem dos registros de condição mais recentes. A última comunicação e a janela de manutenção são consultadas separadamente, evitando confundir silêncio do equipamento com uma falha física confirmada. As avaliações anteriores ficam armazenadas para comparação e rastreabilidade.

Exemplo de cadastro e condição simulados:

| ID | Tipo | Local ilustrativo | Estado atual | Criticidade | Redundância |
| --- | --- | --- | --- | ---: | --- |
| CFTV-001 | CFTV | BR-116 / km 100 | Operacional | 2 | Sim |
| PMV-002 | PMV | BR-116 / km 120 | Degradado | 5 | Não |
| SAT-003 | SAT | BR-116 / km 145 | Indisponível | 4 | Não |

Bases simuladas: [ativos.csv](dados/ativos.csv), [condicao.csv](dados/condicao.csv) e [tendencia.csv](dados/tendencia.csv). Os [cenários alternativos](dados/cenarios.csv) servem como casos de teste separados. Localizações e coordenadas fictícias.

### 3.2 Busca, ordenação e atualização

Listas permitem percorrer e ordenar avaliações com `sorted()`; dicionários permitem localizar ativos por ID [4].

| Operação | Abordagem |
| --- | --- |
| Busca sequencial | Percorre os registros até localizar o desejado. Custo O(n). |
| Busca binária | Divide o espaço de busca a cada etapa; exige dados ordenados pela chave. Custo O(log n). |
| Consulta por dicionário | Localiza um ativo diretamente pelo ID. Custo médio O(1). |
| Ordenação | Organiza as avaliações por prioridade e risco. Custo de pior caso O(n log n) com a ordenação do Python. |

MySQL [5] permite consultar por ID, tipo, localização e período, mantendo o histórico entre execuções. O banco utilizará InnoDB, chaves primárias e estrangeiras para preservar os vínculos entre registros e índices para acelerar consultas, principalmente por ativo e data. Novas medições são inseridas sem substituir as anteriores; horários usam UTC e valores têm unidades definidas.

### 3.3 Índice de saúde (opção C)

O índice H representa a condição do equipamento em uma escala de 0 a 100. São quatro dimensões de 0 a 100, calculadas em uma janela de 24 horas.

| Variável | Significado e cálculo |
| --- | --- |
| D | Disponibilidade: 100 × minutos com função confirmada / minutos com estado conhecido. |
| A | Pontuação dos alarmes: começa em 100 e perde 10 pontos por alarme leve, 25 por grave e 50 por crítico, até o mínimo de 0. |
| Q | Qualidade funcional: 100 × testes aprovados / testes válidos. |
| M | Inspeção: 100 se em dia e sem pendências; 60 se vencida ou com pendência não crítica; 0 se houver pendência crítica confirmada. |

Alarmes de mesma origem e código são agrupados em episódios (iniciados ou ativos na janela). Os testes de qualidade dependem do tipo de ativo. Inspeções sem registro ou métricas sem amostras válidas são dados insuficientes.

A fórmula proposta é:

```text
H = 0,40 × D + 0,30 × A + 0,20 × Q + 0,10 × M
```

A disponibilidade recebe mais peso por representar a prestação do serviço. Alarmes mostram sinais de degradação; qualidade distingue estar online de funcionar corretamente. Inspeções têm peso menor por serem menos frequentes. Os pesos somam 1 e precisam ser validados com dados reais.

Exemplos de cálculo:

| Ativo | D | Alarmes leves/graves/críticos | A | Q | M | H |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| CFTV-001 | 100 | 1/0/0 | 90 | 100 | 100 | 97 |
| PMV-002 | 95 | 2/1/0 | 55 | 80 | 60 | 76,5 |
| SAT-003 | 50 | 0/2/1 | 0 | 40 | 0 | 28 |

No PMV, por exemplo, os dois alarmes leves e um grave resultam em A = 100 - 20 - 25 = 55. Aplicando a fórmula, H = 38 + 16,5 + 16 + 6 = 76,5. O ativo ainda funciona, mas já apresenta sinais que justificam acompanhamento mais próximo.

Indicadores adicionais: alarmes por severidade, cobertura da telemetria, tempo desde a última comunicação e MTTR (soma dos tempos de reparos corretivos concluídos / número desses reparos). A disponibilidade operacional D considera apenas períodos com estado funcional conhecido; para evitar que a perda de comunicação fique invisível, haverá também a disponibilidade de monitoramento.

```text
Disponibilidade de monitoramento = 100 × minutos com comunicação válida / minutos previstos de monitoramento
```

O período previsto exclui apenas janelas de interrupção previamente registradas e autorizadas. Fora delas, o tempo sem comunicação após o limite de tolerância é contabilizado como indisponibilidade de monitoramento do ativo, mesmo sem confirmação de defeito físico. Os tempos de parada planejada e de estado funcional desconhecido são apresentados separadamente. Se não houver minutos previstos, o indicador fica sem valor.

### 3.4 Classificação dos ativos (opção B)

| Condição | Critério inicial |
| --- | --- |
| Normal | H maior ou igual a 80. |
| Atenção | H entre 60 (inclusive) e 80 (exclusive). |
| Crítica | H menor que 60, ou falha funcional ou alarme crítico ativo confirmado. |
| Indeterminada | Dados insuficientes ou desatualizados, sem falha confirmada. |

Falhas confirmadas têm precedência sobre H. Sem falha confirmada, a condição é indeterminada se faltar uma dimensão, se a cobertura da janela (proporção com estado conhecido) for inferior a 90% ou se a telemetria tiver mais de 15 minutos. São limites iniciais, ajustáveis ao tipo de equipamento; a mesma tolerância é usada no controle de comunicação do protótipo.

**Perda de comunicação:** o CMA verifica a última transmissão e consulta as janelas autorizadas de interrupção. Se a tolerância for ultrapassada sem uma janela ativa, registra indisponibilidade de monitoramento e abre um alerta. A condição técnica fica indeterminada quando não houver evidência suficiente; a prioridade de verificação é definida pela criticidade. Durante uma janela autorizada, a ausência esperada é registrada como parada planejada, sem alerta por silêncio. Se a comunicação não retornar ao fim da janela e o limite de tolerância já tiver sido ultrapassado, o alerta é aberto. Uma falha confirmada continua tendo precedência, mesmo durante a manutenção.

| Situação simulada | Comunicação | Condição técnica | Recomendação |
| --- | --- | --- | --- |
| CFTV sem transmitir há 20 min, sem aviso | Indisponível | Indeterminada | P3 — verificar rede, alimentação e ativo (C = 2). |
| Mesmo CFTV, com interrupção autorizada em andamento | Parada planejada | Indeterminada | P4 — acompanhar retorno, na ausência de outro problema. |
| PMV sem transmitir há 20 min, sem aviso | Indisponível | Indeterminada | P1 — verificar com urgência (C = 5). |

Os cenários acima são alternativos, não substituem os três registros da base principal. O arquivo de cenários também inclui o teste de uma parada planejada cujo prazo terminou sem retorno da comunicação.

![Fluxograma de classificação](diagramas/classificacao.png)

O pseudocódigo exemplifica o uso de funções, condições e repetições:

```text
para cada ativo:
    registros = consultar_historico(ativo, ultimas_24_horas)
    comunicacao = avaliar_comunicacao(ativo, registros, janelas_autorizadas)
    registrar_alerta_se_inesperada(comunicacao)
    validos = validar_dados(registros)
    H = calcular_saude(registros) se validos, senao nulo
    condicao = classificar(ativo, registros, H)
    R = calcular_risco(H, ativo.criticidade) se H existir, senao nulo
    tendencia = analisar_historico(ativo)
    prioridade = priorizar(condicao, R, ativo.criticidade, tendencia, comunicacao, ativo.redundancia)
    salvar_avaliacao(ativo, H, R, condicao, comunicacao, prioridade, motivos)
ordenar avaliacoes por prioridade, risco e criticidade
```

H pode ser calculado para uma falha confirmada se os dados forem válidos; a condição permanece crítica. Dados ausentes não recebem nota automaticamente.

## 4. Frente 3 — Arquitetura e inteligência de decisão

### 4.1 Arquitetura proposta (opção C)

![Arquitetura do CMA](diagramas/arquitetura.png)

A aquisição, o cálculo e a interface são separados para permitir mudanças independentes.

| Camada | Responsabilidade |
| --- | --- |
| Fontes e aquisição | Receber cadastros, históricos e registros operacionais. No protótipo, importar arquivos CSV; futuramente, integrar APIs ou adaptadores. |
| Validação | Conferir IDs, datas, unidades, duplicatas e qualidade dos registros. Separar dados inválidos para revisão. |
| Armazenamento | Manter o cadastro e o histórico em MySQL, com acesso pelo backend via SQLAlchemy. |
| Diagnóstico | Calcular o índice de saúde, identificar a condição e analisar tendências. |
| Decisão | Combinar condição, risco e criticidade para recomendar uma ação. |
| API (FastAPI) | Disponibilizar ativos, avaliações, tendências e fila de manutenção em JSON; validar solicitações e registrar revisões. |
| Painel (React) | Consumir a API, exibir gráficos, mapa, alertas e fila, e permitir consultar ou revisar recomendações. |
| Histórico de decisões | Guardar entradas, versão das regras, motivos e revisões feitas pelo gestor. |

A primeira versão usa arquivos simulados. Futuras integrações por API não exigirão refazer os indicadores. O CMA recomenda ações, sem controlar os equipamentos da rodovia. A análise será mantida no backend Python, enquanto o React ficará responsável pela interface. A separação permite evoluir o painel sem reescrever os algoritmos de manutenção.

### 4.2 Criticidade, risco e prioridade (opção A)

A saúde indica a condição técnica; a criticidade, o impacto da indisponibilidade. Ativos com a mesma saúde podem ter prioridades diferentes.

| Criticidade (C) | Impacto da perda da função |
| ---: | --- |
| 1 | Pequeno, com alternativa disponível. |
| 2 | Limitado, com redundância suficiente. |
| 3 | Relevante, com alternativa parcial. |
| 4 | Elevado, com pouca redundância. |
| 5 | Função essencial à segurança ou operação, sem alternativa adequada. |

A criticidade depende do trecho, da função e da redundância. Para combinar saúde e impacto, propõe-se:

```text
R = (100 − H) × (C / 5)
```

R varia de 0 a 100: quanto pior a saúde e maior a criticidade, maior o risco. Não representa uma probabilidade de falha.

| Risco (R) | Prioridade inicial | Ação |
| --- | --- | --- |
| 0 a menos de 10 | P4 | Monitorar. |
| 10 a menos de 30 | P3 | Inspecionar. |
| 30 a menos de 60 | P2 | Programar manutenção. |
| 60 a 100 | P1 | Priorizar atendimento. |

Para evitar que a média esconda problemas graves, aplicam-se estas exceções:

- Falha funcional ou alarme crítico ativo confirmado em ativo com C ≥ 4, ou condição crítica com C = 5: P1.
- Condição indeterminada, inclusive por comunicação inesperadamente indisponível: verificar o equipamento (P1 para C = 5; P2 para C = 3 ou 4; P3 para C = 1 ou 2). Não presumir falha física sem evidência. Em interrupção autorizada, sem falha confirmada nem outra recomendação urgente, P4 para acompanhar o retorno; a regra de indeterminação por silêncio não se aplica nessa janela.
- Condição crítica recebe pelo menos P2; condição de atenção, pelo menos P3.
- Exceção de redundância: uma falha confirmada em ativo de C ≤ 2 pode receber P3, mesmo que o risco numérico indique P2, somente quando a cobertura alternativa estiver comprovadamente funcionando e não houver impacto independente à segurança. Nesse caso a ação é inspecionar e organizar o reparo; se a redundância não estiver comprovada, mantém-se a regra geral.
- Tendência válida de atingir H = 60 nos próximos 14 dias, estando H acima de 60: pelo menos P2 se C ≥ 4, ou P3 nos demais casos.

A exceção de redundância substitui a prioridade inicial e o mínimo P2 da condição crítica apenas no cenário descrito. Fora dessa exceção e da parada planejada, prevalece a maior urgência (P1 é a maior). Nenhuma delas reduz uma urgência independente de segurança ou uma falha de alta criticidade. Dentro da mesma prioridade, ordenar pelo maior risco conhecido, depois pela criticidade e pelo ID; registros sem R ficam após os que têm risco calculado na mesma prioridade.

Aplicando as regras aos dados simulados:

| Ativo | H | C | R | Condição | Ação final |
| --- | ---: | ---: | ---: | --- | --- |
| CFTV-001 | 97 | 2 | 1,2 | Normal | P4 — Monitorar. |
| PMV-002 | 76,5 | 5 | 23,5 | Atenção | P2 — Programar manutenção devido à tendência de degradação. |
| SAT-003 | 28 | 4 | 57,6 | Crítica | P1 — Priorizar atendimento por falha confirmada. |

A ordem de atendimento é SAT, PMV e CFTV. O SAT já perdeu sua função; o PMV ainda funciona, mas tende a piorar em um trecho de alta criticidade.

Um segundo cenário demonstra a decisão de priorizar a prevenção: se o CFTV-001 sofresse falha total e apresentasse todas as dimensões de saúde zeradas na janela (H = 0, C = 2, R = 40), mas as demais câmeras comprovadamente mantivessem a cobertura necessária, receberia P3 pela exceção de redundância. O PMV-002 continuaria em P2, mesmo ainda funcionando, porque sua degradação ameaça diretamente a operação e não existe alternativa equivalente. Assim, o painel seria atendido antes da câmera. A falha do SAT-003, sem redundância e de alta criticidade, continuaria em P1. Esse cenário alternativo não modifica a base principal.

Cada decisão registra os indicadores, data, versão da regra e motivo. Alterações feitas pelo gestor devem guardar a justificativa sem apagar a avaliação original.

### 4.3 Tendência de degradação (opção B)

A regressão linear simples ajusta uma reta a um conjunto de observações [6]. Neste projeto, x representa os dias e H representa o índice de saúde. A inclinação da reta indica a variação estimada da saúde por dia.

Exemplo do PMV-002:

| Dia (x) | Saúde observada |
| ---: | ---: |
| 0 | 94,5 |
| 3 | 88,5 |
| 6 | 82,5 |
| 9 | 76,5 |

Neste exemplo simulado, a reta ajustada é `H = 94,5 − 2x`. O equipamento perde dois pontos por dia. Resolvendo a equação para H = 60, chega-se ao dia 17,25, ou seja, 8,25 dias depois da última avaliação.

![Tendência de saúde do PMV](diagramas/tendencia.png)

A projeção indica quando H pode atingir o limite, não a data real de uma falha. Para aumentar a prioridade, o teste inicial exige quatro avaliações válidas em dias distintos, inclinação negativa e R² ≥ 0,7 (qualidade do ajuste). O horizonte é de 14 dias e a série deve ser revista após manutenção. A série simulada é linear de propósito; esses critérios ainda exigem validação.

### 4.4 Painel operacional

![Esboço do painel do CMA](diagramas/painel.png)

| Visualização | Objetivo |
| --- | --- |
| Resumo de indicadores | Mostrar ativos críticos, indeterminados, alertas de comunicação, paradas planejadas, disponibilidade e ativos com previsão de degradação. |
| Gráfico de barras | Comparar o índice de saúde dos equipamentos. |
| Gráfico de linhas | Visualizar o histórico e a tendência estimada da saúde. |
| Mapa | Localizar os ativos e identificar problemas por trecho. |
| Fila de manutenção | Organizar os equipamentos por prioridade, com risco e motivo. |
| Detalhes do ativo | Consultar alarmes, medições, inspeções e avaliações anteriores. |

Filtros: tipo, rodovia, condição, prioridade e período. O painel identifica dados desatualizados e utiliza texto além das cores. A disponibilidade operacional média exclui ativos sem cobertura suficiente, informando quantos foram excluídos; a disponibilidade de monitoramento inclui as perdas inesperadas de comunicação. O painel destaca os ativos com tendência de degradação para facilitar a programação de intervenções. A imagem mostra a base principal de três ativos e é um esboço, não um sistema funcional.

### 4.5 Análise computacional e inteligência artificial

O protótipo começa com regras e regressão linear, métodos mais fáceis de testar e explicar sem históricos suficientes de falhas. Em uma etapa futura, a detecção de anomalias poderá identificar comportamentos incomuns; modelos supervisionados poderão estimar risco quando houver dados confiáveis de falhas. Será necessário separar treino e teste no tempo e avaliar alertas falsos e falhas não detectadas.

O objetivo é apoiar a decisão do gestor, não substituí-la.

## 5. Plano da Sprint 2

### Tecnologias

| Tecnologia | Motivo da escolha |
| --- | --- |
| Python 3 | Implementar os cálculos, regras e testes com funções separadas. |
| CSV | Simular a entrada de dados sem depender de acesso à infraestrutura da Motiva. |
| MySQL (InnoDB) | Armazenar o histórico em um banco cliente-servidor, com transações e suporte a acessos concorrentes [5]. |
| SQLAlchemy | Organizar os modelos e as consultas do backend Python ao MySQL [11]. |
| Alembic | Versionar as alterações na estrutura do banco [12]. |
| Docker Compose | Padronizar a execução local do frontend, backend e banco [13]. |
| FastAPI | Expor os serviços Python por API REST, validar dados e documentar o contrato com OpenAPI [9]. |
| React + TypeScript | Construir o painel com componentes reutilizáveis, mantendo a interface separada das regras de negócio [7]. |
| Vite | Preparar o ambiente de desenvolvimento e build do frontend [10]. |
| Git/GitHub | Manter o histórico das alterações e a documentação. |
| unittest | Validar os cálculos e as regras de classificação. |

Streamlit foi considerado pela rapidez de prototipação, mas o projeto adotará React por já ser uma tecnologia familiar ao integrante e por oferecer maior controle da interface. A combinação com FastAPI mantém Python para análise e evita acoplar os cálculos ao painel. O custo é configurar dois ambientes e definir o contrato entre eles; para limitar esse esforço, será usado um backend modular único, sem microsserviços. O integrante também optou por MySQL desde o início, em vez de um banco embarcado, considerando que o CMA poderá receber medições enquanto gestores consultam o histórico. O MySQL exige configurar um servidor e cuidar de credenciais, mas evita uma troca de banco apenas para ampliar a concorrência. O Docker Compose facilitará a configuração local, com volume persistente para os dados. O banco será acessado apenas pelo backend, com credenciais em variáveis de ambiente e um usuário com permissões limitadas.

Contratos iniciais da API (proposta): `GET /ativos`, `GET /ativos/{id}/historico`, `GET /avaliacoes`, `GET /prioridades`, `GET /alertas` e `POST /avaliacoes/{id}/revisoes`. As regras são executadas no backend e não duplicadas no React.

### Sequência de desenvolvimento

| Etapa | Entrega esperada |
| ---: | --- |
| 1 | Configurar MySQL e o ambiente Docker Compose, definir os modelos SQLAlchemy, criar a migração inicial com Alembic e importar os arquivos CSV, rejeitando registros inválidos e duplicados. |
| 2 | Implementar o controle de comunicação e janelas de manutenção, o índice de saúde, a condição e o risco; reproduzir os valores simulados. |
| 3 | Implementar a regressão e a fila de prioridades, obtendo P1 para SAT, P2 para PMV e P4 para CFTV na base principal; testar a exceção de redundância. |
| 4 | Expor as consultas pela API FastAPI e desenvolver o painel React com filtros, gráficos, mapa e histórico. |
| 5 | Registrar os motivos das recomendações e permitir a revisão justificada pelo gestor. |
| 6 | Testar limites de saúde, dados ausentes, parada planejada e seu término, perda de comunicação, falhas, redundância, empates e séries insuficientes. Documentar a execução. |

O protótipo deverá reproduzir os resultados e explicar as prioridades sem depender de sistemas externos.

## 6. Conclusão

A manutenção preditiva é a finalidade principal do CMA. A separação entre saúde, comunicação e criticidade evita tratar todos os alarmes da mesma maneira e permite considerar a redundância real dos equipamentos. O histórico permite identificar sinais de degradação antes da perda de função. A escolha de React, Python e MySQL busca permitir que o protótipo evolua sem acoplar as análises à interface e sem depender de um banco embarcado. Como não há dados reais, os parâmetros ainda são experimentais; a Sprint 2 deverá testar sua coerência e preparar a futura validação operacional.

## 7. Uso de inteligência artificial

Ferramentas de IA foram utilizadas como apoio à busca de referências, organização da pesquisa, elaboração inicial do texto, modelagem dos exemplos e produção dos diagramas. A definição da predição como objetivo principal, o tratamento de perdas inesperadas de comunicação, a priorização considerando redundância e a preferência por React e MySQL foram decisões do integrante. A IA auxiliou na formalização dessas decisões em regras, exemplos e arquitetura. Os pesos, limites e demais parâmetros são hipóteses que ainda dependem de validação.

## 8. Referências

1. ANTT. [Infraestrutura Rodoviária — Sensoriamento de Tráfego — Painéis de Mensagens](https://anttlegis.antt.gov.br/action/TematicaAction.php?acao=abrirVinculos&cod_menu=8721&cod_modulo=618&cotematica=18142068). Resolução nº 3.576/2010, revogada em 2022; utilizada somente como referência histórica para as categorias de equipamentos, não como norma vigente.
2. ANTT. [Portal de Dados Abertos — Conjuntos de dados de rodovias](https://dados.antt.gov.br/dataset?_tags_limit=0&groups=rodovias&license_id=cc-by&organization=agencia-nacional-de-transportes-terrestres-antt&res_format=HTML&res_format=KMZ). Referência para a existência de cadastros de SAT, PMV e CFTV; os registros deste projeto não foram extraídos do portal.
3. U.S. Department of Energy. [Operations and Maintenance Challenges and Solutions](https://www.energy.gov/cmei/femp/operations-and-maintenance-challenges-and-solutions). Conceitos de manutenção corretiva, preventiva e preditiva.
4. Python Software Foundation. [Tutorial Python — Estruturas de dados](https://docs.python.org/pt-br/3/tutorial/datastructures.html). Listas, dicionários e ordenação.
5. MySQL. [MySQL 8.4 Reference Manual — Introduction to InnoDB](https://dev.mysql.com/doc/refman/8.4/en/innodb-introduction.html). Transações, integridade referencial e concorrência.
6. NIST/SEMATECH. [Engineering Statistics Handbook — Linear Least Squares Regression](https://www.itl.nist.gov/div898/handbook/pmd/section1/pmd141.htm). Fundamentos da regressão linear por mínimos quadrados.
7. React. [Quick Start](https://react.dev/learn). Organização da interface em componentes.
8. Motiva + FIAP. Enunciado do Challenge 2026 — Sprint 1 (material fornecido na atividade).
9. FastAPI. [Funcionalidades](https://fastapi.tiangolo.com/pt/features/). Validação de dados e documentação OpenAPI.
10. Vite. [Getting Started](https://vite.dev/guide/). Ambiente de desenvolvimento e build para React e TypeScript.
11. SQLAlchemy. [MySQL and MariaDB](https://docs.sqlalchemy.org/en/20/dialects/mysql.html). Integração do backend Python com MySQL.
12. Alembic. [Tutorial](https://alembic.sqlalchemy.org/en/latest/tutorial.html). Gerenciamento de migrações de banco de dados.
13. Docker. [Docker Compose](https://docs.docker.com/compose/). Configuração e execução de aplicações com múltiplos contêineres.

Referências eletrônicas verificadas com apoio de IA em 2 de dezembro de 2026; as referências de React, FastAPI e Vite foram consultadas na revisão de arquitetura, e as de MySQL, SQLAlchemy, Alembic e Docker Compose na revisão da persistência. Os dados simulados, diagramas, fórmulas de saúde e risco e respectivos parâmetros são propostas para o projeto, não valores retirados das referências.
