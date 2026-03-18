o que acontece quando há pacotes duplicados em vários rep

- o apt escolhe a **versão mais recente**
    - se adicionarmos um rep PPA que tenha uma versão mais recente do que a do rep oficial, será esse a ser instalado
      
    
- um **rep com maior prioridade**, os pkg desse rep serão instalados **mesmo que não sejam os mais recentes**
 ![Exported image](Exported%20image%2020260318233606-0.png)  
 - pode haver conflitos de dependências
    - se os pkg do novos pacotes tiverem **dependências diferentes, pode haver erros** ao tentarmos instalar ou atualizar pkg
    - em alguns casos pode ser necessário **forçar a instalação de um pkg específico**
    - **como evitar:**
        - se quisermos garantir sempre a origem de um mesmo rep, colocamos maior preferência