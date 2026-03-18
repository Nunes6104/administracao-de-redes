File System Table é usado para definir partições que devem ser montadas automaticamente sempre que o sistema arranca  
Podemos:

- montar automaticamente partições, definir pontos de montagem e controlar as opções de montagem
 
Passos:  
verificar o UUID da partição  
**command sudo blkid /dev/sda3**

![Exported image](Exported%20image%2020260318234919-0.png)  

Criar ponto de montagem (se não existir), editar ficheiro (etc/fstab)  
verificar se está tudo correto com o ficheiro (etc/fstab), configurar montagem  
**command sudo mount -a**

- se não tiver output está tudo okay

**command df -hT**

- para remover a montagem basta adicionar um **#** no inicio da linha no **fstab ou simplesmente remover a linha**