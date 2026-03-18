command chmod [permissões] fileName
 
Duas formas de usar chmod  
**Modo Simbólico:**  
chmod u+x script.sh # adiciona permissão de execução para o dono  
chmod g-w exemplo.txt # remove permissão de escrita do grupo  
chmod o+r exemplo.txt # dá permissão de leitura a outros  
**Modo numérico (cada permissão tem um número):**  
**r = 4 | w = 2 | x = 1**  
chmod 755 script.sh
 
7 (4 + 2 + 1) -\> Owner permissões read, write, execute  
5 (4 + 1) -\> Grupo permissões de read, execute  
5 (4 + 1) -\> Outros permissões de read, execute