**coração do SO**, camada que faz ponte entre hardware e software
 
|   |   |
|---|---|
|**Função**|- gestão de processos - criação, agendamento, comunicação entre processos<br>- gestão de memória - distribuição da RAM, memória virtual, buffers<br>- drivers de hardware - interação com discos, rede, USB, gráfica, etc<br>- sistema de ficheiros - leitura/escrita de discos<br>- segurança e permissões - controlo de acesso a recursos|
|**Localizado**|/**boot/vmlinuz - versão**<br><br>  <br><br>o **initrd(initramfs)**, ajuda a montar o sistema de ficheiros root:  <br>**/boot/initrd.img - versão**|
|**Comandos úteis**|![Exported image](Exported%20image%2020260318233701-0.png)|
|**Kernel Boot**|assim que o GRUB carrega:<br><br>![Exported image](Exported%20image%2020260318233703-1.png)  <br><br>kernel após ser carregado:<br><br>![Exported image](Exported%20image%2020260318233705-2.png)|