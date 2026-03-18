Systemd é o init System mais usado nas distrib linux mordernas

- **primeiro processo iniciado pelo Kernel** (PID 1) após a montagem do sistema de ficheiros raiz
- Se o Kernel é o "motor" do linux, o **Systemd é o "painel de controlo"** que põe tudo a funcionar depois do arranque
 
**Funções:**

- **inicia todos os serviços** essenciais do sistema (**rede, som, login, GUI, etc**)
- garante que **dependências entre serviços** são respeitadas
- gere alvos de arranque (antigos runlevels)
- faz **logging centralizado via journald**
- permite controlar tudo com um command: **systemclt**
 
Veio substituir antigo **SysVinit** (baseado em scripts shell)

![Exported image](Exported%20image%2020260318233708-0.png)

apenas distribuições como (Devuan, AntiX ou Slackware) ainda usam sysVinit
   

**Comandos Úteis**

![Exported image](Exported%20image%2020260318233713-1.png)

o systemD não é apenas um substituto do SysVinit, mas sim um **ecossistema completo de gestão de sistema**, podendo susbtituir cron, rsyslog, ntpd e outros componentes isolados