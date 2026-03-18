|   |   |
|---|---|
|criar utilizador|**useradd** [opções] nomeUser|
|criar user simples (sem dir home e  <br>sem shell definido)|**useradd** nomeUser|
|criar user com dir home (-m) e shell  <br>(-s) específico|**useradd -m -s** /bin/bash nomeUser|
|definir pass|**passwd** nomeUser|
|modificar um user|**usermod** [opções] nomeUser|
|alterar o nome do user|**usermod -l** novoUserName UserName|
|mudar dir home do user|**usermod -d** /novo/dir userName|
|adicionar user ao grupo|**usermod -aG** groupName UserName|
|eliminar user|**userdel** [opções] userName|
|eliminar user sem apagar dir home|**userdel** userName|
|eliminar o user e seu dir home|**userdel -r** userName|