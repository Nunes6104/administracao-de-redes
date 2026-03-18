- **estrutura de dados** usada pelo sistema de ficheiros para **guardar informações sobre um ficheiro ou diretório**, exceto o nome

![Exported image](Exported%20image%2020260318233835-0.png)  

- cada file ou dir tem um **inode único**
- sistema usa inodes para aceder aos ficheiros - o nome do ficheiro ou diretório é apenas o rótulo
- número de ficheiros é **limitado pelo número de inodes disponíveis**
- quando se formata um sistema de ficheiros (como **ext4**) o número de inodes é definido no **momento da criação e é fixo**
- **problema comum:**
    - o disco tem espaço livre, mas sistema de ficheiros não tem mais inodes, logo não é possível criar mais ficheiros
 
**Como se relaciona o nome com o inode**

- nome do ficheiro está guardado na **entrada do dir pai**, que aponta para o **inode correspondente**
- o mesmo inode pode ser acedido por **diferentes nomes** (são os **hard links**)
 
**Command ls -i**  
output:

- 123456 documento.txt
- 123456 -\> **número do inode** daquele ficheiro
- dir guarda um par **nome \<-\> inode**