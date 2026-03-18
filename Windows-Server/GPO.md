**GPO - Group Policy Object** é o conjunto de **definições que define o aspeto de um sistema e o seu comportamento para um grupo** definido de utilizadores ou dispositivos

- as GPOs podem estar associadas a Sites, Domínios ou Unidades Organizacionais, criam configurações de máquina ou de utilizador e aplicado individualmente ou a grupo de objetos
- microsoft fornece um programa que permite utilizar a **Group Policy Management Console (GPMC)**, podemos criar GPOs que definem políticas baseadas no registo, **opções de segurança, instalação e manutenção de software, de scripts e redireccionamento de pastas**

![Exported image](Exported%20image%2020260318233304-0.png)

**Local GPO**

- coleção de GPOs que se aplicam apenas ao **computador local e aos utilizadores que iniciam sessão** nesse computador
- usadas quando as configurações são aplicadas a um único computador ou utilizador do Windows, existe por defeito em todas as instalações Windows

**Non-Local GPO**

- utilizadas quando as definições têm de ser **aplicadas a um ou mais computadores ou users**
- aplica-se a computadores ou users quando estão **ligados a objetos por AD**, tais como Sites, Domínios ou OU

**Starter GPO**

- permite criar e ter um **grupo pré-configurado de definições que representam uma baseline** para qualquer GPO a ser criada
- definições, estão pré-configuradas, sempre que se criar uma GPO usando uma **Starter como modelo**
 
**GPO e segurança dos dados**

- existem algumas GPOs que podem ajudar a proteger a infraestrutura de uma empresa
- através da GPOs, uma organização pode **executar scripts, impedir os utilizadores de acederem a determinados recursos** e executar tarefas simples, como forçar a abertura de uma determinada página para todos os utilizadores
    - limitar o acesso ao painel de controlo/ desativa a linha de comandos cmd/ impedir instalações de software
 
**Benefícios:**

- segurança
- **gestão mais eficiente** - permitem criar um **ambiente padronizado** para todos os novos utilizadores e computadores que se juntam ao domínio
- **facilidade de administração e atualização** - patch de segurança, Windows Update….
- **melhor e mais eficiente aplicação de políticas de passwords**
- **configuração do redireccionamento** de pastas, por ex, "Meus documentos", "Minhas imagens"….
 
**Limitações das GPOs:**

- **executadas sequencialmente** - pode levar a delays pois seguem uma ordem
- **flexibilidade é limitada** - GPOs só podem ser aplicados a utilizadores ou computadores
- **limitações de Ativadores** - só podem ser aplicados no arranque, no inicio de sessão ou em intervalos definidos. Não podem "reagir" a alterações
- **difícil manter** - não existe uma opção de pesquisa ou filtro incorporada para **encontrar uma definição específica** numa GPO
- **sem controlo de versão** - se for efetuada uma alteração incorreta, não é possível saber qual **foi a alteração ou quem a afetou**
 
**Ordem de processamento das GPOs** - afeta as definições que são aplicadas ao computador ou ao utilizador final

- esta ordem de processamento é conhecida como **LSDOU: Local, Site, Domain, OU**
- primeiro lugar é processada a política do computador Local, seguida das políticas do AD do Site, Domain e em seguida políticas das OUs
- as GPOs em OUs aninhadas aplicam-se primeiro a partir da OU mais próxima da raiz e continuam a partir daí

![Exported image](Exported%20image%2020260318233305-1.png)  

**Forçar Aplicações das GPOs**

- por defeito as GPOs são atualizadas a cada **90min** para máquinas e utilizadores, e a cada 5min para Domain Controllers
- é possível forçar esta utilização, a qualquer momento com o comando

![Exported image](Exported%20image%2020260318233306-2.png)

- Comando rspo.msc

![Exported image](Exported%20image%2020260318233311-3.png)

- Resultante Set of Policy, é possível ver a lista de GPOs aplicadas