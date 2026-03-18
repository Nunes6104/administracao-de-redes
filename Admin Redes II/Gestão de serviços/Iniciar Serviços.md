**SysVinit** (antigo): serviços controlados por scripts que se localizam em dir como **/etc/init.d/**

- **scripts executados no arranque** para iniciar ou parar serviços
 
**Systemd** (moderno): serviços controlados através de **unit files**, localizado em **/etc/systemd/** e **/lib/systemd/system/**

- **systemd** responsável por **iniciar** e **manter** os serviços durante o **ciclo de vida do sistema**
 
**Unit Files**

- descreve o **comportamento de um serviço, a forma como deve ser iniciado, o que faz**, como deve ser reiniciado, entre outras opções
- escrito no formato **INI** com várias secções tais como:
 
/etc/systemd/system/apache2.service

|   |   |   |
|---|---|---|
|[Unit]|[Service]|[Install]|
|**Description:** fornece **descrição** simples sobre o serviço<br><br>  <br><br>**After:** define quando serviço apache deve ser **iniciado** durante o **processo de arranque**|**ExecStart, ExecReload, ExecStop: especificam comandos** para iniciar, reiniciar e parar o serviço<br><br>  <br><br>**PIDFile:** define onde **PID** do apache é **armazenado**. Systemd usa este ficheiro para monotorizar o processo<br><br>  <br><br>**PrivateTmp:** define se o serviço pode usar dir **/tmp** partilhado com outros processos<br><br>  <br><br>**User** e **Group:** definem o user e grupo sob o apache será **executado**<br><br>  <br><br>**LimitNOFILE:** define **limite de ficheiros abertos** para o serviço<br><br>  <br><br>**Restart:** define politica de reinicio do serviço, **on-failure**, reinicia automaticamente em caso de falha|**WantedBy:** define quando serviço será iniciado durante o arranque do sistema.  <br>Multi-user.target -\> pode ser usado por múltiplos users do sistema|
|![Exported image](Exported%20image%2020260318233753-0.png)|![Exported image](Exported%20image%2020260318233757-1.png) ![Exported image](Exported%20image%2020260318233759-2.png)|![Exported image](Exported%20image%2020260318233801-3.png)|