Logical Volume Manager é um sistema de gestão de volume lógicos, que permite tratar o armazenamento de forma muito mais flexível do que as partições tradicionais (MBR, GPT)  
Permite:

- criar volumes lógicos dinâmicos
- agrupar vários discos
- redimensionar volumes
- fazer snapshots
 
Organizado em 3 camadas

![Exported image](Exported%20image%2020260318234922-0.png)  
![Exported image](Exported%20image%2020260318234925-1.png)  

**command para criar Physical Volume**  
**sudo pvcreate /dev/sdb1**
 
**command para criar um Volume Group**  
**sudo vgcreate vg_dados /dev/sdb1**
 
**command para adicionar um PV a um VG já existente**  
**sudo vgextend vg_dados /dev/sdb2**
 
**command para criar um Logical Volume**  
**sudo lvcreate -L 5G -n lv_backup vg_dados**
 
**command para formatar um LV**  
**sudo mkfs.ext4 /dev/vg_dados/lv_backup**
 
|   |   |
|---|---|
|**sudo pvs**|Lista Volumes Físicos|
|**sudo vgs**|Lista Volume Groups|
|**sudo lvs**|Lista Logical Volumes|