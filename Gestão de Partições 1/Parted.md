ferramenta cmd usada para criar, apagar, redimensionar e verificar partições em discos MBR e GPT  
podemos:

- Listar discos e partições, Criar partições, Apagar partições, Redimensionar partições e Definir tabela de partições.
- trabalha interativamente ou em linha direta, ou seja, ou entramos no utilitário e depois digitamos comandos, ou escrevemos o comandos todo de um vez
 
**command sudo parted -l**

- mostra todos os discos e partições, indica o tipo de tabela (**msdos -\> mbr, gpt -\> gpt**)
- informa acerca do tipo do **sistema de ficheiros e do tamanho**
 
**command em linha direta**  
**sudo parted /dev/sda mkpart primary ext4 1076MB 3076MB**

- cria uma partição **primária do tipo ext4 no disco sda**
- inicia o ponto nos 1076MB e acaba nos 3076MB logo **2GB de partição**
- adicionalmente é necessário formatar  
**sudo parted /dev/sda rm 3**

- remove a partição número 3 do disco /dev/sda
- **não apaga os dados do disco**, apenas a referência à partição
 
**sudo parted /dev/sdb mklabel gpt**

- cria uma nova tabela de partições do tipo gpt
- apaga **todas as partições existentes nesse disco**
 
**command modo interativo**  
**sudo parted /dev/sda**

![Exported image](Exported%20image%2020260318234910-0.png)