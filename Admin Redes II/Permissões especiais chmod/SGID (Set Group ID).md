**Ficheiros:**

- quem executa o ficheiro, fá-lo com privilégios do grupo proprietário

**Diretórios:**

- todos os ficheiros criados nesse dir herdam o grupor diretório, e não o grupo do user
- útil em dir partilhados onde queremos que todos os ficheiros pertençam ao mesmo grupo
 
ls -ld projetos/  
drwxr-**sr**-x 2 joana devs 4096 …

- o **s** na permissão do grupo indica que o **SGID está ativo no dir**
- todos os ficheiros criados no dir pertencem ao grupo **devs**, independentemente do grupo do user
 
**command chomd g+s diretório**