**Organização**

- mantém os dir **/home, /var, /tmp,** separados evita que possíveis erros ou falta de espaço num dir afete todo o sistema

**Segurança**

- se o dir **/tmp** estiver numa partição separada montada com opções restritivas, evitar falhas de segurança

**Facilidade de Backup e recuperação**

- permite formatar ou restaurar o sistema sem apagar os dados pessoais

**Multi-boot**

- possibilita instalar vários SO no mesmo disco
 
**Partições MBR**  
**Primárias**

- máximo 4, podem conter sistemas de ficheiros ou ser utilizadas no arranque

**Estendidas**

- uma partição primária pode ser estendida e contém partições lógicas
- **serve como container** para outras partições

**Lógicas**

- criadas dentro de uma partição estendida
- usadas quando necessário ultrapassar 4 partições primárias

![Exported image](Exported%20image%2020260318233910-0.png)  

**Partições GPT**  
Todas as partições são equivalentes (apenas partições com ID únicos e bem definidos)

- **suporta até 128 partições** por defeito (sem necessidade de ser estendida)