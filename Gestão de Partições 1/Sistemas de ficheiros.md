Sistema de ficheiros ou **Filesystem** é a forma como o **sistema operativo organiza e armazena dados** em dispositivos de armazenamento

- define a forma como os ficheiros são **nomeados, armazenados, acedidos, protegidos e organizados** dentro das partições de um disco
 
|   |   |
|---|---|
|Disco|dispositivo físico de armazenamento (/dev/sda)|
|Partição|divisão lógica do disco (/dev/sda1)  <br>cada partição pode ser usada independentemente|
|Volume|Partição mais simples ou um volume lógico gerido por LVM|
|Sistema de ficheiros|instalado em cima de um volume (ext4, xfs, btrfs)  <br>permite armazenar dados com estrutura (pasta,ficheiros, permisões…)|
 ![Exported image](Exported%20image%2020260318234927-0.png)  

**Conceitos técnicos do Sistema de ficheiros**

|   |   |
|---|---|
|**Inode**|cada ficheiro é representado por um inode, que **guarda metadados** (permissões, Owner, timestamps, localização do disco)|
|**Journaling**|**regista alterações antes de aplicá-las**, previnindo corrupção em caso de falha elétrica|
|**superbloco**|**área especial de um sistema de ficheiros (filesystem)** que guarda metadados críticos sobre o próprio sistema de ficheiros  <br>sem superbloco, o kernel **não sabe como aceder aos dados do sistema de ficheiros**|
 ![Exported image](Exported%20image%2020260318234930-1.png)

**ext4 -\>** desktops, servidores genéricos  
**xfs -\>** servidores com grandes volumes  
**btrfs -\>** servidores modernos com suporte a snapshots e backups rápidos