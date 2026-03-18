processo é o programa a ser executado

- processo gerido **Kernel** do SO, aloca recursos como CPU, memória e disp. I/O
- processo composto por várias informações, como o espaço de **memória utilizado**, o **PID** (identificador único), o **estado** que se encontra
- **comunicação** entre processos pode ocorrer de diferentes formas, como **sinais ou pipes**
 
|   |   |   |
|---|---|---|
|**PID (Process ID)**|identificador único de cada processo, cada processo tem um PID distinto|comando **ps lista todos os processos** com o seu PID|
|**PPID (Parent Process ID)**|identificador do processo que gerou o processo atual, ou seja é o PID do processo pai|comando **pstree mostra árvore de processos**|
|**UID (User ID)**|identificador do user que iniciou o processo|**controlo de permissões**, e permitir que somente o user controla os próprios processos|
|**Estado do Processo**|processos têm diferentes estados "a correr", "suspensos", "bloqueados", etc||
 
|   |   |
|---|---|
|**Processos em primeiro plano**|processos que estão a ser **executados no terminal**, como o utilizador a interagir diretamente com eles, quando executamos um editor de texto como o **nano** ou **vim** no terminal|
|**Processos em segundo plano**|processos executados **sem a necessidade de interação direta do utilizador**, tipicamente iniciados com **&** no final de um comando, ex: no comando **sleep 60 &** a utilização do **&** vai fazer com que o comando **sleep seja executado em segundo plano**, permitindo continuar a usar o terminal enquanto espera pelo resultado|
|**Processos Zômbis**|processos que **terminaram a sua execução**, mas cujos recursos não foram libertados, pelo sistema, porque **processo pai ainda não leu o código de saída do processo**|
|**Processos órfãos**|processos cujos **processo pai terminaram antes deles**  <br>o **init** (ou **Systemd**) torna-se o novo "pai" desses processos órfãos|