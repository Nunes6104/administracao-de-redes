resolução de dependências em pacotes locais

![Exported image](Exported%20image%2020260318233546-0.png)

- o ultimo comando faz com que o apt
    - leia os pkg que o dpkg tentou instalar
    - verifica as dependências em falha
    - tenta instalar auto tudo o que falta
 
Para distribuições Red Hat/Rocky o pkg .rpm o DNF pode resolver as dependências reinstalando o pkg .rpm tratando-o como pkg remoto (funciona mas não típico)
 
para pacotes locais Red Hat/Rocky

![Exported image](Exported%20image%2020260318233548-1.png)