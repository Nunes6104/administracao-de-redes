**Workgroup**

- rede de computadores **windows ponto a ponto**, em que os utilizadores tem credenciais de início de sessão **apenas no seu sistema e não noutros**
- tem uma administração distribuída em que **cada máquina** é gerida de forma independente
- cada dispositivo tem o seu próprio armazenamento dedicado
 
**Domínio**

- **rede cliente/servidor** em que os utilizadores podem **iniciar sessão a partir de qualquer dispositivo no domínio**
- tem uma **administração centralizada** e todos os dispositivos podem ser geridos a partir de um dispositivo central
- prefere armazenamento centralizado e todos os dados do utilizador podem ser armazenados de forma centralizada
 
**Utilizadores e as Ous (Unidades Organizacionais)**

- algo fundamental numa AD são as Ous e as contas de utilizador
- **Contas de Utilizador** servem para definir quem são os utilizadores, como se autenticam e como conseguem acesso aos recursos
- **OUs** são uma espécie de pasta que permite organizar os objetos da AD tornando mais fácil a sua visualização, gestão e localização
- Neste caso as contas de utilizador ficarão guardadas nas Ous
- As Ous guardam todos os objetos criados na AD tais como computadores, utilizadores, grupos…

![Exported image](Exported%20image%2020260318233257-0.png)  

**Security Groups**

- podemos **atribuir permissões a recursos partilhados**
    - quando um utilizador "inicia sessão" num computador, a **máquina cria o "access token"** do utilizador. O token de acesso contém todos os **SIDs (Security Ids) dos security groups** de que o utilizador é membro

**Distribution Groups**

- podemos criar **listas de distribuição de email num ambiente Microsoft Exchange**
    - **não é possível** atribuir permissões a **distribution groups**, e mesmo que acontecesse não teria efeito, porque **SIDs não estão incluídos no distribution groups**
 
**Group Scope**

![Exported image](Exported%20image%2020260318233259-1.png)  

**Local Group**

- **grupo locais da máquina**. Diferentes dos Domain local, mas importantes
- criados, definidos e estão **disponíveis apenas para o computador específico**
- não é recomendada a criação de novos grupos locais nos computadores do domínio
- grupos Utilizadores e Administradores são os únicos grupos locais a serem geridos  
**Domain local group**

- **recomendado para gerir permissões de recursos** porque este grupo pode ser aplicado em qualquer parte do domínio
- pode incluir membros de qualquer tipo no domínio e membros de domínios confiáveis
- se precisarmos de **gerir o acesso, de múltiplos utilizadores**, a uma coleção de pastas num ou mais servidores, colocamos um **domain local group** e gerimos as permissões através do grupo  
**Global group**

- essencialmente para definir **coleções de objetos de domínio** (utilizadores, outros Global groups e computadores) com base, ex em funções empresariais
- servem principalmente como grupos de funções
- **grupos de utilizadores** baseados na sua função (HR, Marketing)
- **grupos de computadores** baseados na sua função (Workstations)  
**Universal group**

- são uteis em florestas com vários domínios
- permitem que se definam funções ou se giram recursos que **abrangem mais de um domínio**
- cada **Universal Group é armazenado no domínio onde foi criado**, mas os membros que o constituem são armazenados no **global catalog e replicados em toda a floresta**
- não deve ser usado em **florestas com apenas um domínio**

**Universal group caching**

- se localizações estiverem separadas por ligações WAN lentas ou pouco fiáveis, a **prática é colocar um Global Catalog em cada localização**
- Problema - aumento do tráfego de replicação / Solução - Fazer Universal Group Caching
- quando um utilizador tenta iniciar sessão pela primeira vez, o **Domain Controller obtém a associação**, desse user, aos **Universal groups a partir do Global Catalog**
- estas informações são **colocadas em cache nesse DC** para esse site indefinidamente e são atualizadas **periodicamente a cada 8horas**, podem ser atualizados até **500 membros de Universal groups de cada vez**
- **Vantagens**:
    - tempos de inicio de sessão mais rápidos/ não é necessária atualização de hardware para suportar Global Catalog/ baixo consumo de largura de banda da rede
 
**gMSAs (Group Managed Service Accounts)**

- serviços são processos que permitem ao windows executar determinadas tarefas
- **Problema**: em serviços que necessitam ser executados por **ordem de uma conta de utilizador**
- **Solução**: criar uma **conta de "ninguém"** gerida pelo **Active Directory** e que ninguém sabe a password
- O **AD faz a gestão da conta trocando a password nos ciclos definidos** e os serviço, desde que estejam preparados para esse cenário, serão configurados de forma transparente
- As **gMSAs não podem ser criadas graficamente**, apenas powershell
    - Criamos uma **KDS Room Key** (key que permite ao **Kerberos atribuir permissão à própria conta de fazer reset da sua password e delegar** os computadores a possibilidade utilizarem esta conta e obterem a password)

![Exported image](Exported%20image%2020260318233300-2.png)  

- comando foi desenvolvido pensando em infraestrutura de grandes dimensões e espalhadas por áreas geográficas alargadas, por isso leva 10h a ficar concluída, garantindo total replicação
- **-EffectiveImmediatly** - permite ficar disponível no DC onde foi executado, mas leva 10h para estar em toda a infraestrutura
- **-EffectiveTime ((get-date).AddHours(-10)** - permite dar a volta ao período de espera de 10h, tendo efeito imediato

![Exported image](Exported%20image%2020260318233301-3.png)