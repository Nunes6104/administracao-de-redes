|   |   |
|---|---|
|**/boot**|kernel (vmlinuz), initrd, GRUB, ficheiros de arranque<br><br>- contém tudo o que é **necessário para o arranque**|
|**/etc**|**ficheiro de cfg** do sistem (ex: fstab, hostname, network)<br><br>- onde SystemD e outros services vão **buscar cfg**|
|**/bin**|binários essenciais (ex: ls, cp, bash)<br><br>- disponivel mesmo em modo recuperação|
|**/sbin**|binários de administração (ex: reboot, fsck, systemclt)<br><br>- usado por admin e scripts de sistema|
|**/lib**|bibliotecas partilhadas para **/bin e /sbin**<br><br>- necessário para binários funcionarem|
|**/usr**|programas, comandos e bibliotecas do user<br><br>- parte do sistema completo (não critico para arranque)|
|**/var**|dados variáveis: logs, pool, pacotes<br><br>- onde ficam **logs do journal, apt, etc**|
|**/proc**|sistema de ficheiros virtual do kernel<br><br>- **ver info sobre processos, kernel, dispositivos**|
|**/sys**|interface com kernel/ hardware<br><br>- permite **ver e alterar parameter** do sistema|
|**/dev**|dispositivos do sistema (discos, terminais, etc)<br><br>- kernel cria isto no boot via **udev**|