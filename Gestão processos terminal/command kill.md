utilizado para **enviar sinais a um processo, podendo ser utilizado para o terminar**

- por padrão é o **SIGTERM**, que pede ao processo para terminar de forma **limpa**
- para "matar" um processo usamos kill e o PID

![Exported image](Exported%20image%2020260318233740-0.png)  

- para **forçar** um processo a terminar, podemos enviar um sinal **SIGKILL**, que termina imediatamente o processo
- SIGTERM – Valor 15 (default)
- SIGKILL – Valor 9 (Emergency Stop)

![Exported image](Exported%20image%2020260318233742-1.png)  

**Killall** permite terminar todos os processos que correspondam a um **nome específico**

![Exported image](Exported%20image%2020260318233743-2.png)