Todos os dir estão divididos pela sua função e propósitos em grupos:

|   |   |   |   |
|---|---|---|---|
|**Dir de comandos Essenciais**|/bin, /sbin, /urs/bin, /urs/sbin|guardam binários (programas) que users e admin usam  <br>estão no **PATH** podem ser executados diretamente  <br>/sbin e /urs/sbin -\> requer sudo|dir que guardam comandos usados via terminal|
|**Dir de CFG**|/etc|contém todos os ficheiros de cfg|sempre que instalamos um serviço ou queremos configurar algo no sistema, é aqui onde devemos aceder|
|**Dir de Arranque**|/boot|contém o Kernel, initrd, e ficheiros GRUB  <br>essencial para processos boot|sem o dir /boot o sistema não arranca, onde vive o coração do Kernel e do GRUB|
|**Dir do Kernel e Hardware**|/proc, /sys, /dev|pseudo-sistemas de ficheiros, guardam informação em tempo real|dir criados dinamicamente pelo kernel  <br>servem para comunicar com hardware e obter informações em tempo real|
|**Dir de User e Dados Variáveis**|/home, /var, /tmp|guardam dados que mudam constantemente  <br>**/home -\> user files**  <br>**/var -\> logs, mails, cache, database**  <br>**/tmp -\> temporary files**|reside aqui parte dinâmica do sistema, ficheiros pessoais, logs e dados temporários|
|**Dir de Bibliotecas**|/lib, /lib64|bibliotecas partilhadas (equivalente a DLLs no windows)  <br>necessários para bin funcionarem|sempre que **programa precise de uma função externa**, é aqui que a vai buscar  <br>se **faltarem lib, muitos programas funcionam com muitos erros** ou nem funcionam|