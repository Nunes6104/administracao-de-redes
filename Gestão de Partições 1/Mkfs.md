make File System comando para criar um sistema de ficheiros numa partição, tornando-a utilizavel pelo SO  
podemos:

- podemos formatar uma partição, escolher sistema de ficheiros (ext4, xfs, vfat, ntfs) e montar partição

![Exported image](Exported%20image%2020260318234914-0.png)  

**Para formatar a partição sda3**

![Exported image](Exported%20image%2020260318234915-1.png)

**command sudo mkfs.ext4 /dev/sda3**

- mkfs.ext4 -\> comando para criar sistema de ficheiros ext4
- /dev/sda3 -\> partição onde sistema de ficheiros será
- UUID -\> (no output) - identificador único da partição (usado depois no etc/fstab)
- 524288 4k blocks -\> número de blocos e tamanho de cada bloco
 
**command sudo mount /dev/sda3 /mnt/dados**

- **monta** a partição **sda3** na pasta **/mnt/dados**
- mount é usado para **ligar (montar) uma partição ao sistema de ficheiros**, tornando-a acessível numa pasta específica (ponto montagem)
- com **mount**, podemos tornar uma partição acessível, montar dispositivos externos e **montar temporariamente até ao próximo boot**
 
**Para verificar se partição ficou montada**  
**command df -hT**
 
**Para desmontar Partição**  
**command sudo unmount /mnt/dados**

- **Nota:** montar uma partição com mount não é permanente, no prox boot será desmontada, para montar automaticamente temos de configurar o /etc/fstab)