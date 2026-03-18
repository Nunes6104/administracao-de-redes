- qualquer **domínio** de **Active Directory** tem de fazer parte de uma **Floresta e de uma árvore**
- mesmo que criemos apenas um domínio e nesse momento só tenhamos uma floresta, depois de tudo configurado teremos um **domínio, uma Floresta e uma Árvore**
- num diagrama, **domínio** é representado por um triângulo
- Para efeitos de Administração quando uma empresa se encontra espalhada por uma área geográfica alargada
    - existe **domínios filho** que estão **ligados ao domínio pai**, por **relações de confiança**, **permitem a partilha de recursos entre os domínios**
    - **cada domínio** tem os seus **Domain Admins** que controlam o seu próprio domínio
    - podem existir filhos de filhos
- Neste exemplo existem 4 Domínios, 1 Árvore e 1 Floresta

![Exported image](Exported%20image%2020260318233232-0.png)   
**Floresta**  
Para que **dois domínios façam parte da mesma Floresta**, existe um conjunto de regras que devem ser seguidas

- os domínios a adicionar à floresta devem sê-lo quando são criados, ou seja, **devem ser adicionados no momento em que são criados**
- não é possível em um domínio que já exista, seja **adicionado à floresta já existente**. Por exemplo quando duas empresas se fundem
- **é possível criar uma relação de confiança entre os dois domínios**, contudo, tecnicamente **são duas florestas**

![Exported image](Exported%20image%2020260318233233-1.png)  

- quando **dois domínios fazem parte da mesma Floresta**, partilham o mesmo **Schema**, que é a uma parte da **base de dados do Active Directory responsável pela criação dos objetos e respetivos atributos**
- podemos estabelecer uma relação de confiança entre dois **domínios já existentes**, ambos podem partilhar recursos, mas alguns **tipos especiais de objetos não serão replicados** pois o **Schema é diferente**
- se **dois domínios pertencerem à mesma Floresta partilharão o Global Catalog**
- é **através do global catalog** que podemos encontrar **objetos no domínios**
- o **primeiro domínio** a ser criado é chamado **Root Domain**
 
**Active Directory**

- **Grupos de Segurança** são usados para atribuir permissões de acesso a recursos.
- **Grupos de Distribuição** são usados principalmente para enviar emails para grupos de usuários
 
- temos o **Domain Controller** que contém uma Base de Dados, **o Active Directory**
- o nome dessa base de dados é **NTDS.dit**
- antigamente db com 3 partições
    - configuration/ schema/ domain
- Microsoft acrescentou mais uma
    - Application(Custom)

![Exported image](Exported%20image%2020260318233234-2.png)  

**Partição Configuration**

- só pode existir **uma partição de configuração** por **floresta**
- contém informações sobre a **estrutura do Active Directory de toda a floresta**, incluindo
    - domínios/ sites/ domain Controllers/ serviços disponiveis
- As informações de configuração **são replicadas para todos os Domain Controllers** de uma floresta
 
**Partição Schema**

- só pode haver uma **partição schema por floresta**
- armazenada em **todos os Domain Controllers** de uma floresta
- partição schema contém **definições de** **todos os objetos e atributos que podem ser criados no diretório** assim como regras para os criar e manipular
- informações de Schema são **replicadas para todos os domain controllers** com definições e atributos
 
**Partição Domain**

- podem existir **muitas partições Domain por floresta**
- armazenadas em todos os **domain controllers do domínio**
- contém informações sobre **utilizadores, grupos, computadores e unidades organizacionais**
- replicadas para todos os controladores de domínio desses domínio
- todos os objetos em cada **partição Domain numa floresta são armazenados no Global Catalog** com apenas um subconjunto dos respetivos valores e atributos
 
**Partição Application**

- é uma partição custom porque podemos decidir o que queremos guardar
- ex: se uma empresa **desenvolve aplicações que criam um determinado tipo de objetos no Active Directory**, a informação desses objetos podem ser guardadas nesta partição e **replicada para os outros domain controllers**, designados por nós
- não tem uma vasta utilidade
- é uma função muito específica que é atribuída a um Domain Controller
    - contém subconjunto de atributos de todos os objetos de outros domínios na mesma floresta
    - dá suporte a pesquisa de objetos através da floresta
- não replica todos os atributos dos objetos, mas sim um **subconjunto desses atributos**
 
**Global Catalog**

![Exported image](Exported%20image%2020260318233236-3.png)

- **assiste nos logins**
- **contem subconjuntos dos restantes objetos no domínio**
- **contem os membros dos Universal Groups**