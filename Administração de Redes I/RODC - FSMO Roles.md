**RODC (Read Only Domain Controller)**

- windows NT server tinha uma forma diferente de se contruir um domínio
    - existia o **PDC - Primary Domain Controller / BDC's - Backup Domain Controllers**
    - PDC era para leitura e escrita e BDC era só leitura
- RODC, **replica o Domain Controller mas só de leitura**, sem possibilidade de escrita, permite que se faça cache apenas das passwords dos 10 utilizadores, **não replicando as passwords dos demais na rede**
- se mais algum user ou admin do domínio tentar fazer login, usa o Pass-through authentication

![Exported image](Exported%20image%2020260318233241-0.png)   
**FSMO Roles (Flexible Single Master Operation Roles)**

- conjunto de funções/tarefas (roles) que só podem existir, em modo operacional, num domain controller
- são 5 roles
    - 2 florest level roles
    - 3 domain level roles
 
**Florest Level Roles**

![Exported image](Exported%20image%2020260318233243-1.png)

**Domain Naming Master**

- gere a **partição de configuração do Active Directory**
- garante que todos os nomes dos **domínios são únicos**, em toda a floresta, por isso só existe um "master"
- é consultado/informado sempre que se adiciona ou se remove um domínio na Floresta

**Schema Master**

- responsável pela execução de **atualizações ao schema do diretório**
- único que o pode fazer em toda a Floresta
- quando o **uptdate schema está concluido** o mesmo é replicado para os outros DCs
 
**Domain Level Roles**

![Exported image](Exported%20image%2020260318233244-2.png)

**RID Master (Relative Identifier Master)**

- todos os objetos no domínio têm um identificador único, o **SID - Security Identifier Domain**
- RID é a sequência final do SID e permite **identificar qual o DC onde o objeto foi criado**
- RID Master atribuí estes **ID's**, através da alocação de pools de **500 valores decimais a cada DC**

![Exported image](Exported%20image%2020260318233246-3.png)  

**Infraestructure Master**

- **Regista as referências do domínio**
- recordando o Global Catalog

![Exported image](Exported%20image%2020260318233247-4.png)  

**PDC Emulator Master**

- **age como Time server do domínio**
- qualquer alteração de **segurança que aconteça num DC é replicado primeiro para o PDC** Emulator Master
- é a autoridade suprema nos conflitos de segurança, as **group policies residem no PDC Emulator Master**
- PDC Emulator da raiz do domínio **sincroniza as horas com um servidor na internet**, todos os PDC Emulator "filhos" usam o PDC raíz para sincronizarem as horas

![Exported image](Exported%20image%2020260318233248-5.png)  

**Transfering vs Seizing**

- Mudar FSMO Roles é uma tarefa normal, nalgumas circunstâncias num AD
- o processo de mudança pode ser feito por 2 motivos:

**Transfering**

- necessidade de mudança de um ou mais roles, de um DC para outro, mantendo os 2 DC's em funcionamento
- realizado por opção, tendo os 2 DC's em funcionamento

**Seizing**

- numa perspetiva de reposição de serviços por falha do DC que continha roles, quando apenas o DC de destino está em funcionamento
- último recurso e apenas quando DC que contém roles não tem hipótese de voltar a funcionar

![Exported image](Exported%20image%2020260318233251-6.png)