timers são uma alternativa moderna ao **cron**, mais integrados com o **systemd**

- permitem configurar tarefas com mais controlo e fiabilidade (logs através do journalctl)
- necessário dois ficheiros tipo unit file:
    - etc/systemd/system/NomedoServiço.service
    - **etc/systemd/system/Temporizador.timer**
- é necessário ainda informar o sistema que existe um novo serviço, para isso damos reload dos daemons:
    - **sudo systectl daemon-reload**
- e por fim ativar o temporizador:
    - **sudo systemctl enable --now Temporizador.timer**

![Exported image](Exported%20image%2020260318233856-0.png)  

Para verificar se o serviço está ativo

- **command systemctl list-timers**

![Exported image](Exported%20image%2020260318233857-1.png)  

Para verificar status de execução do serviço

- **command systemctl status backup.service**

![Exported image](Exported%20image%2020260318233859-2.png)  

Para ver estado de execução do Timer

- **command systemctl status backup.timer**

![Exported image](Exported%20image%2020260318233901-3.png)  

Para ver logs de execução do serviço

- **command journalctl -u backup.service**