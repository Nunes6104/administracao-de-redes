tem como objetivo **protejer ficheiros dentro de diretórios públicos**, como /tmp, para que **apenas o Owner do ficheiro o posssa apagar ou alterar o seu nome**, mesmo que outros tenham permissões
 
ls -ls /temp  
**drwxrwxrwt** 10 root root 4096 …

- o **t** no final indica que o sticky bit etá ativo
- /tmp é usado por todos os users, mas ningém pode apagar os ficheiros dos outros
 
**command chmod +t diretorio**