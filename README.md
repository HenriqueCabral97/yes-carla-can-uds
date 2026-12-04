# Yes, CARLA CAN com diagnóstico UDS

Extensão acadêmica do [Yes, CARLA CAN original](https://github.com/luigiluz/yes-carla-can), de Luigi Luz, sob licença MIT. Esta versão apresenta um cliente UDS, uma ECU simulada e a integração com o IDS temporal. O código atua no veículo simulado no CARLA.

## Instalação

1. Instale o CARLA 0.9.15 no Windows e prepare o Ubuntu no WSL2 com suporte gráfico, SocketCAN, vcan e CAN Gateway.
2. Baixe o código pelo GitHub e coloque a pasta do projeto no Ubuntu em `~/yes-carla-can-uds`.
3. No Ubuntu, com Conda instalado, execute:

   ```bash
   sudo apt install can-utils iproute2 kmod python3-tk
   conda create -n n4s_env python=3.9 tk pip
   conda run -n n4s_env pip install -r requirements.txt
   conda run -n n4s_env python -m pytest -q tests
   ```

4. Abra o CARLA no Windows. No Ubuntu, execute `bash ~/yes-carla-can-uds/abrir_yescarla.sh`. Para usar o lançador do Windows, dê dois cliques em `Yes CARLA CAN.cmd` depois de colocar a pasta no local indicado.

O CARLA é instalado separadamente. A licença e os créditos do código original estão no arquivo LICENSE.

## Windows + WSL Ubuntu — validação do CAN e do IDS temporal

O CARLA 0.9.15 roda no Windows. O cliente CARLA, os controles e o CAN virtual
rodam no Ubuntu com o ambiente Conda n4s_env. Com o servidor já aberto no
Windows, execute no Ubuntu:

    cd ~/yes-carla-can-uds && ./1_up_environment.sh --external-carla

O script usa o gateway do WSL como endereço do Windows. Use CARLA_HOST se
precisar indicar outro endereço, e CARLA_PORT para mudar a porta RPC padrão 2000.
O cliente e os controles usam a mesma interface e o mesmo DBC. Os logs ficam
em .yescarla_run. Execute ./2_down_environment.sh para encerrar os módulos
registrados, mantendo o servidor externo no Windows.

### Comparação do IDS

Partindo dos módulos parados e do CARLA já aberto no Windows:

    cd ~/yes-carla-can-uds && ./1_up_environment.sh --external-carla --no-uds && ~/miniconda3/envs/n4s_env/bin/python -u validar_ids_temporal.py "traffic_logs/validacao_ids_$(date +%Y%m%d_%H%M%S)"

Mantenha o veículo parado durante a comparação. Sem a opção --reference,
o script primeiro forma uma referência em uma janela de 60 segundos sem UDS.
Depois mede duas janelas independentes de 60 segundos com os mesmos módulos.
Na primeira, não há consultas UDS. Na segunda, a ECU responde a oito consultas
TesterPresent em instantes espaçados irregularmente. O cliente usa 7E0 e a
ECU 7E8. O script registra os intervalos efetivos entre as consultas. Cada
captura de teste é avaliada com as duas referências, em instâncias novas do
mesmo detector e com a mesma tolerância temporal.

Use --reference para reutilizar a referência normal e executar somente as
duas janelas de teste. Use --existing-ecu quando o UDS já estiver ligado
pelo lançador. Durante a comparação, deixe o painel UDS sem solicitações
manuais para manter o perfil de tráfego previsto.

A referência nova calibra os IDs periódicos observados e inclui os eventos do
DBC como esporádicos. O campo observed_frames informa quais IDs foram
efetivamente observados no treino, inclusive se o evento 610 (invasão de faixa)
ocorreu. Uma janela com o veículo parado não cobre manobras, colisões, portas
ou radar. Os resultados medem alertas no cenário executado. Os alertas em 7E0
e 7E8 indicam que o diagnóstico autorizado está fora da referência normal.
O IDS usa identificadores e tempos entre quadros, sem verificar a autorização
da sessão ou o conteúdo da mensagem.

A pasta produzida reúne as capturas, a referência e comparacao.json.
Quando o script sobe a sua própria ECU, inclui também o log da ECU.
O teste de chave incorreta está disponível separadamente na opção Extra
do lançador.

### Resultados de 24/11/2026 com carga UDS periódica

Neste experimento anterior, a ECU respondeu ao TesterPresent programado
uma vez por segundo.

As evidências estão em [traffic_logs/validacao_ids_20261124_154955](traffic_logs/validacao_ids_20261124_154955).
A referência anterior é [normal_uds_baseline_60s_parsed_statistics.json](traffic_logs/normal_uds_baseline_60s_parsed_statistics.json).
A referência nova é [referencia_normal_sem_uds.json](traffic_logs/validacao_ids_20261124_154955/referencia_normal_sem_uds.json).
O treino registrou 4.830 quadros de 12 IDs periódicos, sem UDS.

| Janela independente | Quadros | Alertas na referência anterior | Alertas na referência nova |
| --- | ---: | ---: | ---: |
| Sem UDS | 4.839 | 2.836 | 24 |
| Com UDS | 4.964 | 2.962 | 144, sendo 24 no tráfego normal e 120 em UDS |

Sem UDS, os alertas no tráfego normal caíram de 58,6% para 0,50% dos
quadros capturados. Nas duas janelas, os 24 alertas residuais coincidiram com
duas pausas que afetaram os 12 IDs periódicos. A causa das pausas não foi
isolada. Cada janela teve 12 primeiras amostras que apenas inicializaram
o cálculo de intervalos. Com UDS houve 60 requisições 7E0 e 60 respostas 7E8,
todas sinalizadas como IDs ausentes da referência de tráfego normal.
[Contagens por ID](traffic_logs/validacao_ids_20261124_154955/comparacao.json)

O ID 610 foi verificado à parte. Uma mudança controlada de faixa no CARLA
gerou dois quadros legítimos. A referência anterior sinalizou os dois e a
nova aceitou ambos como eventos esporádicos.
[Captura da mudança de faixa](traffic_logs/validacao_ids_20261124_154955/evento_faixa_610.log)

O teste SecurityAccess recebeu 50 03 para a entrada na sessão Extended e
7F 27 35 (InvalidKey) para a chave incorreta.
[Teste da chave](traffic_logs/validacao_ids_20261124_154955/chave_incorreta.log)
O cliente CARLA, o módulo de controles e a ECU encerraram normalmente
durante a validação.
[Registro de encerramento](traffic_logs/validacao_ids_20261124_154955/encerramento.log)

### Lançador no Windows

Abra o CARLA no Windows e depois dê dois cliques em **Yes CARLA CAN.cmd**.
Escolha **1** para iniciar os módulos com UDS ou **2** para iniciar sem UDS.
O mesmo menu permite trocar de modo. Ao escolher **2**, o lançador encerra
a ECU que ele iniciou e mantém o cliente CARLA e os controles ativos.
A primeira preparação da rede CAN no Ubuntu pode pedir a senha do usuário.
O lançador usa a distribuição Ubuntu e o projeto em ~/yes-carla-can-uds.

Com a ECU ligada, escolha **3** no lançador para abrir o painel de diagnóstico.
O painel verifica a comunicação, lê o VIN simulado e permite alternar entre
as sessões Extended e Default. A tela mostra a requisição, a resposta e uma
descrição em português. Escolha **0** para voltar ao lançador.

Após iniciar os módulos, a opção **4** abre uma janela separada com o IDS
temporal ao vivo e a referência normal de 24/11/2026. Continue na janela
principal e use a opção **3** para enviar um TesterPresent ou ler o VIN.
Consultas como TesterPresent e leitura do VIN aparecem como alertas
porque seus IDs estão fora da referência. O monitor ao vivo exibe
separadamente os testes de atuadores confirmados pelo cliente CARLA.
Use Ctrl+C na janela do IDS para encerrar o monitor.

A opção **5 — Extra** abre outra janela com o teste de rejeição de chave
incorreta na ECU simulada e a comparação salva do IDS com e sem UDS.
Na apresentação, termine a consulta em uma janela antes de iniciar outra
consulta UDS, pois elas compartilham os mesmos IDs de requisição e resposta.

### Demonstração com consultas UDS sob demanda

Na captura de 60 segundos em
[validacao_uds_consultas_manuais_20261124](traffic_logs/validacao_uds_consultas_manuais_20261124),
foram feitas três consultas manuais no painel. A verificação da comunicação,
a leitura do VIN e a entrada em Extended ficaram separadas por 12,891 s e
6,904 s. As três consultas produziram nove quadros CAN UDS, quatro com ID 7E0
e cinco com ID 7E8. A leitura do VIN inclui quadros adicionais do ISO-TP.
A referência normal sinalizou os nove quadros UDS. Os outros 4.566 quadros
daquela janela passaram sem alerta.

A opção **Extra → 2** mostra esta captura ao lado da janela sem UDS
registrada anteriormente. São janelas de mesma duração tomadas em execuções
distintas. A diferença nos alertas do tráfego normal entre elas não pode
ser atribuída ao UDS. A captura mostra o comportamento do IDS para consultas
manuais e o experimento periódico anterior permanece documentado acima.

### Testar ECUs no veículo simulado

Com o carro parado, abra o painel UDS pela opção **3** do lançador e
escolha **5 — Testar ECUs**. As rotinas do projeto permitem testar pisca-alerta,
farol baixo, portas, freio de serviço e luz de ré. O teste da ré acende a luz
sem movimentar o carro. A abertura das portas depende do modelo escolhido.
Os testes duram de dois a três segundos e devolvem o controle ao simulador.

Cada teste envia uma solicitação UDS de RoutineControl. O pisca-alerta usa
uma solicitação, uma resposta e três ciclos locais de ligar e desligar.
O temporizador local não envia requisições UDS a cada piscada.
A resposta UDS inicial confirma a entrega do pedido. Em seguida, o painel
mostra o andamento e a conclusão informados pelo cliente CARLA, sem enviar
consultas periódicas pelo barramento. O pisca-alerta mostra os ciclos
efetivamente aplicados pelo cliente. Veículo em movimento e teste já em
execução são informados como recusas.

A opção **6** consulta uma vez o último resultado pela ECU, com o estado
registrado dos atuadores. A opção **7** mostra os oito resultados mais recentes,
com horário e resultado. Se o IDS da opção **4** acompanhou o início do teste,
o histórico informa quantos dos dois quadros iniciais ele sinalizou. Essa
contagem não inclui a consulta opcional da opção 6. Os registros ficam em
.yescarla_run/actuator_results. A rotina protegida F001 continua exigindo
a sessão Extended e o desbloqueio de segurança.

A opção **6 — Varredura de ECUs** do menu principal do painel faz uma leitura
UDS do estado atual do veículo. Ela mostra faróis, portas, freio de serviço,
luz de ré, marcha à ré e pisca-alerta. Também identifica um teste de atuador
em execução. Luzes e controles são lidos do veículo CARLA. A indicação das
portas reflete o estado mantido pelo cliente ao enviar os comandos de
abertura e fechamento. A leitura UDS é sob demanda e não aciona o carro.

### Dois caminhos para o pisca-alerta

Na janela de controles, **H** liga ou desliga as duas setas pelo comando
normal de luzes do barramento CAN (ID 60D). No painel UDS, **Testar ECUs →
Pisca-alerta três vezes** envia uma solicitação de diagnóstico (7E0), recebe
uma resposta (7E8) e pede ao cliente CARLA que execute os três ciclos.
A rotina UDS usa o vínculo local com o cliente CARLA para acionar o veículo.

A opção **4** do lançador reconhece os pares de quadros das cinco rotinas
de teste quando eles correspondem a um registro do cliente CARLA. Esses
quadros somam no contador **Quadros UDS de testes reconhecidos**. Os
demais quadros seguem a referência normal. A classificação vale para o
cenário simulado e não autentica o emissor. As comparações salvas continuam
representando o detector original, com a referência sem UDS.

**Ler VIN** retorna o identificador fictício do veículo ativo. O cliente
CARLA gera um valor quando um veículo entra na simulação. Leituras repetidas
do mesmo veículo devolvem o mesmo valor. Ao trocar ou recriar o veículo,
o identificador muda, inclusive se o novo veículo tiver o mesmo modelo.
A ECU devolve condições incorretas (NRC 0x22) enquanto não há um veículo
ativo. O identificador é exclusivo da demonstração.
