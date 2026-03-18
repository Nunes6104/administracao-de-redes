**File Share - FS**

- partilha de ficheiros permite a várias pessoas utilizarem os mesmos dados de ficheiros
- existem permissões para editar criar ou apenas leitura

**Vantagens**

- poupa tempo
- elimina as múltiplas versões dos ficheiros
- poupa dinheiro
- evita perda dados
- as permissões de ficheiros limitam o acesso

**Desvantagens**

- potenciais problemas de dados proprietários/plágio
- requer velocidade rede/largura de banda suficientes
- maior risco dos ficheiros serem partilhados publicamente
- maior risco dos ficheiros serem infetados

**Hidden Share**

- consiste numa pasta partilhada, mas utilizador terá de digitar o caminho completo para a pasta
- para criar a pasta "nome da pasta $"
   

**Distributed File System - DFS**

- sistema baseado em múltiplas camadas que permite controlar centralmente todos os recursos de partilha
- múltiplos servidores a partilhar dados, procura é feita em um **único caminho sendo** depois redirecionado para as pastas que necessitam ser acedidas

![Exported image](Exported%20image%2020260318233351-0.png)

DFS permite replicar ficheiros

- através da replicação, podem ser feitas cópias de segurança dos ficheiros ou recolher ficheiros de um determinado escritório
   

**File Services Resource Manager - FSRM**

- serviço do Windows Server que permite **gerir classificar dados armazenados em servidores de ficheiros**
- **Gestão de quotas** - **limitar espaço** que e permitido para um volume ou pasta - **infraestrutura de classificação de ficheiros** - possível **classificar ficheiros e aplicar políticas** com base nessa classificação. Ex. Controlo de acesso dinâmico para restringir o acesso a ficheiros, encriptação e expiração - **tarefas de gestão de ficheiros** - **capacidade de aplicar política ou ação condicional a ficheiros** com base na classificação - **gestão do rastreio de ficheiros** - **controla os tipos de ficheiros que o utilizador armazenar num servidor** de ficheiros. Pode criar **file screening** que **não permite armazenar** ficheiros com uma extensão - **relatórios de armazenamento** - **ajudam a identificar tendências na utilização do disco** e na forma como os dados são classificados, **monitorizar um grupo de utilizadores** e as tentativas de guardar ficheiros não autorizados
         

**File Transfer Protocol - FTP**

- quando ligação FTP é iniciada, é estabelecida **ligação de controlo**, que define parâmetros da ligação onde é estabelecida ligação passiva vs ativa
 
**Passivo**

- servidor FTP **aguarda** que o cliente envie uma **porta e um endereço IP** para se ligar

**Ativo**

- servidor FTP **atribui uma porta**, e o endereço IP será o mesmo do cliente FTP que faz o pedido

**Importância**

- se uma firewall bloquear a porta 20 que os servidores FTP usam para transferir dados
    - se depender do servidor (modo ativo), é provável que seja atribuída ao cliente a porta 20, que está bloqueada
    - se for utilizado no modo passivo podemos contornar esta situação, o cliente FTP pode sugerir uma porta diferente para que ele e o servidor a utilizem

![Exported image](Exported%20image%2020260318233353-1.png)