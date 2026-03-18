|   |   |
|---|---|
|**Enforcing**|aplica políticas **bloqueando acessos** não autorizados|
|**Permessive**|apenas regista o que seria **bloqueado e o que seria permitido**, não impede um tarefa de ser executada|
|**Disable**|totalmente desativo|
 
**Commands**

![Exported image](Exported%20image%2020260318234940-0.png)  

**Para desativar permanentemente**

![Exported image](Exported%20image%2020260318234941-1.png)  

**ls -Z /var/www/html/index.html**  
output:

![Exported image](Exported%20image%2020260318234943-2.png)  

**Contexto**

- etiqueta de segurança, SELinux decide se um processo pode fazer algo com base no seu próprio rótulo (tipo) e no rótulo do ficheiro

![Exported image](Exported%20image%2020260318234944-3.png)

se o contexto fôr diferente não conseguimos ter acesso ao ficheiro
 
**Para mudar Contexto**  
**sudo chcon -t httpd_sys_content_t ficheiro.txt**

- mudar contexto para o apache ler o ficheiro
 
**sudo chcon -t httpd_sys_rw_content_t ficheiro.txt**

- mudar contexto para o apache escrever
 
**Comando chcon é temporário** logo assim que a sessão terminar as alterações voltam ao original, para reverter **restorecon**