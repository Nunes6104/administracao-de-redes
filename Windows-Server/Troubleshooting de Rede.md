**Ping**

- principal comando TCP/IP utilizado para solucionar problemas de conetividade, acessibilidade e resolução de nomes

**Traceroute**

- útil para descobrir os **saltos(routers)** que os dados atravessam, assim comos os atrasos de resposta em cada um desses saltos, que são os que enviam os dados para o seu destino
- também permite localizar em que salto(routers) os dados puderam ser enviados, conhecido **como pontos de falha**

**MTR**

- abreviação de MY Traceroute, ou Matt's Traceroute
- ferramenta que **combina ping e traceroute**, objetivo em analisar o **tráfego de rede hop-to-hop** usando pacotes **ICMP**
- necessita ser instalado em windows(winMTR) em linux vem por defeito

**Nslookup**

- programa que permite através do **nome do host descobrir o endereço IP** correspondente ou o registo no sistema
- usado também para fazer pesquisa de **reverse DNS e encontrar o nome do host a partir do IP**

**NetStat**

- é uma ferramenta de linha de comandos que é utilizada para **apresentar as ligações à rede atuais das portas num computador**
- útil para verificar que serviços podem estar a ser **executados e que portas estão abertas**
- **-a** (mostra todas as conexões TCP/UDP e as portas que estão a escutar a conexão)
- **-n** (mostra todas as conexões TCP/UDP e as portas que estão a escutar a conexão, mas mostra o IP da porta)
- **-b** (mostra os programas que estão conectados)
- **-f** (mostra todas as conexões e portas)

**Nmap**

- ferramenta de **pesquisa de rede que usa pacotes IP** para identificar **todos os dispositivos conectados numa rede** e fornecer informações **sobre os serviços e sistemas operativos que têm em execução**

**iPerf**

- iPerf3 verifica o **desempenho da rede entre dois sistemas de acordo com a velocidade e largura de banda**, utilizada para medir o débito da rede
- necessita instalação nos SO

**TCPDump**

- **analisadores de protocolos**, também conhecidos como **PacketSniffers, capturam dados da rede**
- capturas incluem conteúdo da **camada de transporte, informações da camada de aplicação e informações de cabeçalho**, como endereços físicos e lógicos
- dados obtidos com muito mais valor que o próprio payload