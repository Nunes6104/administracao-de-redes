serviço é um **processo em execução em segundo plano**, sem interação direta sem utilizador

- em linux estes serviços são chamados de **daemons**, estes serviços são fundamentais, especialmente para **servidores e ambientes de produção**
- **serviços** podem ser geridos através de **sistemas de inicialização**, responsáveis por **iniciar, parar, reiniciar e monitorizar** processos
- sistemas de inicialização padrão em linux é o **systemd**, sistemas mais antigos usam **SysVinit**
 
command **systemctl (systemd)**

- ferramenta principal para **gerir serviços** no systemd
- permite **iniciar, parar, reiniciar, verificar o estado e configurar serviços** para iniciarem automaticamente no arranque do sistema
- o comando reiniciar é muito útil para quando é feito alterações nas configurações serviço

**I/P/R/Status um Serviço:**

- **sudo systemctl start/stop/restart/status** apache2  
**Configurar serviço para iniciar/não iniciar no arranque:**

- **sudo systemctl enable/disable** apache2  
**listar todos os serviços ativos:**

- **systemctl list-units --type=service**

![Exported image](Exported%20image%2020260318233750-0.png)  

**verficar logs de um serviço:**

- **sudo journalctl -u** apache2
   

command **Service (SysVinit)**

- ferramenta principal para **gerir serviços** no SysVinit

**I/P/R/status um serviço:**

- **sudo service** apache2 **start/stop/restart/status**