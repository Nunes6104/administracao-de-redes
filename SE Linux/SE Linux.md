Security-Enhanced Linux é um **mecanismo de controlo de acesso obrigatório** (MAC)

- acrescenta uma camada extra de segurança, **limitando aquilo que cada processo ou user pode fazer, mesmo com permissões normais de ficheiros**
- SELinux aplica **rótulos,** onde é definido que sujeitos podem aceder ao objeto
 
**Modelo de permissões user grupos**, por defeito é o **DAC (Discriptive Access Control)**, especificando o Owner, Grupo e outros users  
**Modelo SELinux é o MAC (Mandatory Access Control) complementando o DAC**
 ![Exported image](Exported%20image%2020260318234935-0.png) ![Exported image](Exported%20image%2020260318234937-1.png)