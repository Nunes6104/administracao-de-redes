**Ver estado atual do AppArmor**  
**aa-status**

- mostra os perfis carregados, que estão ativos, em modo enforce ou complain,

![Exported image](Exported%20image%2020260318235016-0.png)  

**Ativar modo restritivo**  
**aa-enforce**

- coloca perfil em modo enforce, regras são aplicadas

![Exported image](Exported%20image%2020260318235018-1.png)  

**Ativar modo permissivo**  
**aa-complain**

- coloca um perfil em modo complain, regista violações, mas não as bloqueia

![Exported image](Exported%20image%2020260318235019-2.png)  

**Desativar um perfil**  
**aa-disable**

- desativa um perfil AppArmor, impedindo que seja aplicado

![Exported image](Exported%20image%2020260318235021-3.png)  

**Atualizar perfis com base nos logs**  
**aa-logprof**

- ajuda a **analisar violações** nos logs e a sugerir alterações para os perfis

![Exported image](Exported%20image%2020260318235026-4.png)  

**Carregar ou atualizar perfis manualmente**  
**apparmor_parser**

- comando de baixo nivel para **carregar, recarregar ou remover** perfis diretamente

![Exported image](Exported%20image%2020260318235027-5.png)

- **sem output em caso de sucesso**

**-r** : **Replace** - Substitui (recarrega) um perfil já carregado.  
**-a** : **Add** - Adiciona um novo perfil (falha se ele já estiver carregado).  
**-R** : **Remove** - Remove um perfil (descarta do kernel).
  
**Ver processos sem proteção**  
**aa-unconfined**

- lista todos os processo que **não têm perfil appArmor associado**

![Exported image](Exported%20image%2020260318235028-6.png)

mostra os binários que correm sem proteção
 
**Ver logs de bloqueio**

- devemos consultar os **ficheiros de log do sistema**, através do journalctl ou ficheiros /var/log

![Exported image](Exported%20image%2020260318235029-7.png)

- apparmor="DENIED" -\> acesso bloqueado
- operation="OPEN" -\> tentou abrir um ficheiro
- profile="/usr/sbin/apache2" -\> perfil envolvido
- name="/var/www/html/teste.php" -\> recurso tentado
- requested_mask="r" -\> tentou ler
- denied_mask="r" -\> leitura negada