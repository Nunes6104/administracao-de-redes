- permite um programa ser executado com privilégios do proprietário do ficheiro, em vez do user que executa
- aplica a todos os ficheiros executaveis
 
ls -l /usr/bin/passwd  
-**rwsr**-xr-x 1 root root 54256 …

- o **s** mostra que o **SUID** está ativo
- o progrma passwd (muda passwords) é executado **como root**, mesmo que seja executado por um **user comum**
 
**command chmod u+s ficheiro**