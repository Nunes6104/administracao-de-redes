**Perfil AppArmor** -\> ficheiro de texto que define o que uma **aplicação pode ou não fazer** (aceder a ficheiros, abrir portas, executar comandos, …)
 
- Pode vir instalado num SO
    - distribuição Ubuntu por exemplo
- Criado manualmente por um administrador
    - admin de sistema pode escrever ou editar perfis localizados em:
    
    etc/apparmor.d/
    
- Gerado automaticamente com ferramentas do AppArmor
    - fornece ferramentas como:
        - aa-genprof -\> para gerar perfil interativo enquanto app corre
        - aa-autodep -\> criar perfil base com dependências mínimas
        - aa-logprof -\> ajustar perfis com base nos logs de violação
 
- Quando instalamos uma aplicação suportada por Apparmor, o sistema pode instalar automaticamente o perfil
- durante a execução o AppArmor carrega os perfis ativos para aplicar restrições em tempo real
- Carregados através do:
    - **sudo apparmor_parser -r /etc/apparmor.d/nome-do-perfil**
 
# Este é um perfil AppArmor para apache2  
#include \<tunables/global\>  
profile **/usr/sbin/apache2** flags=(**complain**) {  
(define que o perfil do apache2 está no modo **permissivo**, **regista violações mas não bloqueia o acesso**)
 
# Permite leitura de ficheiros web públicos  
/var/www/** r,  
(permite o apache ler tudo dentro do dir)
 
# Permite leitura de ficheiros de configuração  
/etc/apache2/** r,
 
# Permite escrita nos logs  
/var/log/apache2/* rw,
 
# Executar binários auxiliares  
/usr/lib/apache2/modules/*.so mr,  
(permite o apache aceda a todos os ficheiros .so (módulos))
 
# Permitir acesso à rede  
network inet stream,