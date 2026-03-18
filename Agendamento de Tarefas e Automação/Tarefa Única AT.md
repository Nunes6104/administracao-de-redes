permite agendar uma tarefa para execução única

![Exported image](Exported%20image%2020260318233853-0.png)  

**command atq (para listar agendamentos at)**  
output:  
4 -\> job ID  
2025-05-04 23:00 -\> hora definida para a execução  
a -\> a queue onde o job está (a é o default)  
user -\> user que definiu o agendamento da tarefa
 
|   |   |
|---|---|
|ver conteúdo da tarefa|**at -c** jobId|
|eliminar agendamento|**atrm** jobId|