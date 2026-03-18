cada user tem permissões e restrições específicas, que determinam o que podem ou não fazer dentro do SO

|   |   |
|---|---|
|**Root**|superutilizador com permissões totais sobre o sistema|
|**users normais**|contas criadas para users comuns, permissões limitadas|
|**users de sistema**|contas criadas automaticamente pelo SO para gerir serviços e processos|
 
**users são armazenadas as info sobre users:**

- **/etc/passwd -** contém lista de users no sistema
- cada linha vem no formato:

![Exported image](Exported%20image%2020260318233810-0.png)  

- ficheiro **/etc/shadow -** contém palavras passe ecriptadas dos users
- ficheiro **/etc/group -** lista os grupos e os users associados a cada um
 
cada user tem um User ID (UID) e cada grupo tem um Group ID (GID)

|   |   |
|---|---|
|UID 0|reservado para o root|
|UID 1-999|utilizadores de sistema (serviços)|
|UID 1000+|users nomais|
 
command **id *userName* -** consultar info sobre uid e gid  
sempre que um user é criado um grupo com o mesmo ID é criado, por default