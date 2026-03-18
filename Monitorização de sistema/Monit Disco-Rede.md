**Disco**

- desempenho do disco é crucial, especialmente em **servidores e sistemas que lidam com grandes volumes de dados**
- a monitorização ajuda a evitar que o sistema fique **sem espaço em disco ou congestionamento** devido a I/O excessivos
- ferramentas:

|   |   |
|---|---|
|**df**|mostra o espaço em disco disponivel e utilizado em todas as partições do sistema  <br>**comando df -h**|
|**du**|mostra o uso dos discos ou dos dir individuais  <br>**comando du -sh /caminho/para/dir \| du -h**|
|**iotop**|mostra **lista de processos que estão a utilizar mais recursos de I/O de disco**, permitindo encontrar processos em gargalos de I/O|
|**dstat**|fornece visão geral em **tempo real de vários recursos do sistema**, incluindo uso de CPU, memória, discos e rede  <br>**comando dstat -cd**|
 
**Rede**

- componente vital, para comunicação entre outros sistemas ou serviços
- ajuda a identificar congestionamentos, latência ou problemas de conectividade
- ferramentas:

|   |   |
|---|---|
|**netstat**|mostra todas as **ligações ativas**, além de mostrar **informações sobre as portas em escuta, protocolos e estados das ligações**  <br>**comando netstat -tuln**|
|**ss**|alternativa rápida e moderna ao netstat  <br>**comando ss -tuln**|
|**iftop**|mostra ligações de rede em tempo real, mostrando **largura de banda para cada ligação**|
|**nload**|visualização **gráfica do uso da banda de rede** em tempo real|