|   |   |
|---|---|
|**getenforced**|mostra modo de funcionamento atual do SELinux<br><br>![Exported image](Exported%20image%2020260318234947-0.png)|
|**sestatus**|mostra resumo completo do estado do SELinux, neste caso com a politica "target" ativa, que é a política padrão do SE e uma das principais<br><br>![Exported image](Exported%20image%2020260318234951-1.png)|
|**setenforced**|altera temporariamente o modo<br><br>![Exported image](Exported%20image%2020260318234953-2.png)|
|**ls -Z**|mostra contexto dos ficheiros/dir<br><br>![Exported image](Exported%20image%2020260318234955-3.png)<br><br>dir **uploads** tem um tipo **httpd_sys_content_t (apenas leitura** para apache**)**|
|**ps -eZ**|mostra contexto SELinux dos processos em execução<br><br>![Exported image](Exported%20image%2020260318234956-4.png)<br><br>apache está a correr com o tipo httpd_t  <br>system_u:system_r:httpd_t:s0 – É contexto  <br>system_u:system_r:**httpd_t**:s0 – É o tipo, com base no qual são definidas as permissões.|
 
**Gerir Contextos com Semanage fcontext**

- adicionar regra persistente
- define qual o tipo SELinux para um caminho
- necessidade de **restorecon para aplicar**

![Exported image](Exported%20image%2020260318234959-5.png)  

Gerir portas com **semanage port**

- permite ao Apache escutar numa porta, não padrão 8080

![Exported image](Exported%20image%2020260318235000-6.png)  

**Diagonóstico de problemas**

- **ausearch**
- verifica negações registadas no SELinux

![Exported image](Exported%20image%2020260318235001-7.png)

avc : denied -\> indica que foi negado  
{ write } -\> indica a ação que foi negada  
pid = 1345 -\> indica o ID do processo bloqueado  
comm = "httpd" -\> indica o comando/processo envolvido
 
**Verificar permissões atribuídas**

- lista tudo o que o Apache (httpd_t) pode fazer segundo as suas políticas

![Exported image](Exported%20image%2020260318235006-8.png)

allow httpd_t httpd_sys_content_t : file { read open getattr };

- permite o apache ler ficheiros públicos (páginas html)
- **allow -\>** permite a ação
- **httpd_t -\>** tipo de domínio (contexto) do processo
- **httpd_sys_content_t -\>** tipo de ficheiro
- **file -\>** tipo de objeto (neste caso ficheiro)
- **{ read open getattr } -\>** permissões de (read, open, e obter atributos)