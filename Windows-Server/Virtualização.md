- Em computação, **virtualização é o processo de simulação de hardware e software** num ambiente virtual(software)
- Exemplos de **hardware e software simulados**
    - Computadores/ Sistemas Operativos/ Armazenamento/ Rede
      
    
- **Tradicionalmente** cada Aplicação/Serviço a correr em cada servidor: **3 Aplicações = 3 Servidores**
 ![Exported image](Exported%20image%2020260318233218-0.png)  

- Virtualização consiste em consolidar num ambiente virtual, de um **único servidor físico, os 3 servidores e as respetivas aplicações ou serviços, sistemas operativos e hardware**
- No exemplo ilustrado um único servidor tem em execução 3 VM's

![Exported image](Exported%20image%2020260318233221-1.png)  

**Num único Servidor Físico** temos:

- 3 servidores (virtuais)
- 3 sistemas operativos
    - Windows/ Linux/ Unix
- 3 Aplicações
    - Email/ Webserver/ Database
- Os únicos recursos de hardware que estão em uso são os do servidor físico onde as VM's estão em execução
- A experiência para o utilizador é a mesma de utilizar 3 servidores físicos diferentes. Não há qualquer diferença
- O nome do software que **corre a virtualização** tem o nome de **hypervisor**
    - Faz com que a máquina possa correr múltiplas máquinas virtuais
    - Responsável por alocar e gerir recursos físicos da máquina tais como
        - Armazenamento/ memória RAM/ CPU's/ entre outros
    - Existem dois tipos de hypervisors
        - Tipo I - Nativos ou Bare-metal/ Tipo II - Hosted
          
        
 
**Tipo I - Hypervisor Nativos ou Bare-metal**

- Executado **diretamente no hardware da máquina** para gerir sistemas operativos _guest_
- Desempenha as mesmas funções do sistema operativo de uma máquina comum, e os recursos da máquina virtual são definidos, pelo hypervisor, diretamente no hardware
- Este tipo de hypervisor é comum em **data centers** **empresariais** ou outros ambientes baseados em servidores

![Exported image](Exported%20image%2020260318233224-2.png)  

**Tipo II - Hosted**

- Conhecido como _hosted Hypervisor_ e é **executado num sistema operativo convencional** como uma aplicação
- Abstrai os sistemas operativos guest, das VM's, do sistema operativo host, da máquina física
- Recursos das VM's são operados **num sistema operacional host**, que é executado no hardware
- Hypervisor típico de utilizadores comuns que desejam **executar vários sistemas operativos** num computador pessoal

![Exported image](Exported%20image%2020260318233227-3.png)