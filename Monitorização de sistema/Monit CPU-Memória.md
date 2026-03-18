**CPU**

- fundamental para verificar se o sistema está sobrecarregado ou se algum processo está a consumir recursos excessivos
- ferramentas:

|   |   |
|---|---|
|top e htop|fornecem uma visão em tempo real da utili do CPU, mostram percentagem de utili, carga média e tempo de execução dos processos|
|mpstat (parte do pacote sysstat)|fornece estatísticas detalhadas sobre o **uso de CPU por cada** **núcleo**, mostra a **utili média do CPU** e de cada núcleo  <br>**comando mpstat -P ALL**|
|iostat|monitorizar CPU como utilização dos discos, fornece analise sobre a **forma como recursos estão a ser utilizados** durante um período de tempo  <br>**comando iostat -c 5**|
 
**Memória**

- utilização excessiva afeta desempenho do sistema
- monit ajuda a garantir que o sistema não fica sem recursos
- ferramentas:

|   |   |
|---|---|
|**free**|fornece informações sobre a memória total, usada, livre, cache e swap  <br>**comando free -h**|
|**vmstat**|mostra informações sobre a memória virtual, processos, I/O, interrupções e o uso de swap  <br>ferramenta útil para obter visão geral do estado do sistema|
|**smem**|análise mais detalhada da memória, incluindo **memória usado para cada processo,** com dados de memória partilhada  <br>**comando smem -rs rss**|