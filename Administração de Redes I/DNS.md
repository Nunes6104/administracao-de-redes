- serviço responsável por mapear nomes e endereços IP
- é uma das peças fundamentais e centrais de todo o active directory

![Exported image](Exported%20image%2020260318233323-0.png)  

Domain name System é uma **base de dados hierárquica e distribuída** composta principalmente por pares de nomes de computadores e endereços IP

- **Distribuída significa que não existe uma base de dados única** que contenha todos os dados
- **Hierárquica significa que não existe uma estrutura** para a forma como as informações são armazenadas e acedidas
- para resolver um nome para um endereço, uma pesquisa DNS requer **várias consultas** a uma **hierarquia de servidores DNS**
 
- DNS pode ser descrito como uma **estrutura em árvore invertida**, toda a árvore DNS tem um nome **DNS NameSpace**
- cada domínio tem um ou mais servidores que são autoritários para esse domínio
- servidores **raíz (root)** mantêm uma base de dados de endereços de outros servidores DNS que gerem nomes de domínio de topo, **TLD (Top Level Domain)**

![Exported image](Exported%20image%2020260318233327-1.png)  

**Zona**

- é um agrupamento de informações DNS que representa um ou mais domínios e possivelmente subdomínios, contém uma variedade de tipos de **registos denominados registos de recursos**, contém informações dos registos da rede
- registos DNS podem ser adicionados e alterados através
    - atualizações estáticas - adm introduz manualmente as informações do registo
    - atualizações dinâmicas - DDNS
 
- Existem **dois tipos de pesquisa DNS**
    - **consulta iterativa -** servidor DNS responderá com a melhor informação que tiver para satisfazer a consulta
    - **consulta recursiva -** processa a consulta até responder com um endereço que satisfaça a consulta ou com uma mensagem "não sei"
- pesquisa DNS típica efetuada por um cliente DNS pode envolver tanto consultas recursivas como iterativas
    - clientes DNS mantêm um ficheiro de texto que pode conter entradas DNS estáticas e o ficheiro é armazenado %systemroot%\System32\drivers\etc num ficheiro com o nome hosts.
 ![Exported image](Exported%20image%2020260318233328-2.png)  

**Servidores dentro de uma zona**

- **Authoritative Server -** detém uma **cópia completa dos registos** de recursos de uma zona
- **Forwarder -** servidor DNS para o qual os **outros servidores DNS enviam pedidos** que eles próprios **não conseguem resolver**
- **Conditional Forwarder -** servidor DNS para o qual outros servidores DNS **enviam pedidos direcionados para um domínio específico**
- **Caching-only Server - não possui zonas** e a sua função é **responder a consultas DNS, efetuar pesquisas recursivas em servidores de raiz ou enviar pedidos** para reencaminhadores e, em seguida, colocar os **resultados em cache**
 
- **poderá ser necessário criar uma zona manualmente no DNS Manager se:**
    - não instalar o DNS na instalação do AD
    - instalar DNS num servidor que não seja DC
    - criar uma zona Stub/ zona secundária para uma zona primária /ou criar uma zona primária ou secundária para o domínio da Internet
 
**Forward e Reverse Lookup Zones**

- antes de criar uma zona, é necessário decidir se se trate de uma Forward ou Reverse Lookup Zone - **Forward Lookup zone (FLZ)** - contém **registos que traduzem nomes em endereços IP**, como exemplo registos A, AAAA e MX
- **Reverse Lookup zone (RLZ)** - contém **registos PTR que mapeiam endereços IP para nomes** e tem o nome do indereço IPv4 dos computadores cujos registos contém
 ![Exported image](Exported%20image%2020260318233329-3.png)  

**Criação Registos DNS dinâmicos**

- quando criados são atualizados ou atribuídos **pelo recurso ou servidor**, é adicionado sempre ao registo um **valor de tempo de vida (TTL) e um carimbo de data e hora**
- TTL especifica o tempo que o registo deve permanecer na base de dados DNS, quando **expira é eliminado da base de dados**
-