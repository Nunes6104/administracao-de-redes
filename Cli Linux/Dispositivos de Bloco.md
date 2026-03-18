- command **lsblk (list block devices) -\>** lista todos os block devices no sistema com base no dir /sys e /dev

![Exported image](Exported%20image%2020260318233517-0.png)  

- lidam com dados em blocos de tamanho fixo, tais como:
    - **dispositivos rigido (HDD, SSD)** / pendrives e cartões de memória / volumes LVM(logical volume manager) / RAID e partições de disco
- fica guardado no **/sys -\>** pasta virtual onde podemos encontrar informação sobre o hardware - lista de todas as pastas virtuais

|   |   |   |   |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|---|
|block|bus|class|dev|devices|firmware|fs|kernel|module|power|
 - **/sys/block -\>** para onde encontramos os **dispositivos de armazenamento** em bloco
- **ls /sys/block -\>** lista todos os dispositivos de armazenamento em bloco
   
![Exported image](Exported%20image%2020260318233518-1.png)  

- **/sys/block/sdX -\>** dentro deste dir encontramos informação detalhada sobre o dispositivo de armazenamento em causa, tais como o seu estado, as suas partições, se é amovivel ou não, tamanho…
- **/sys/block/sdb**

![Exported image](Exported%20image%2020260318233519-2.png)  

**Size**

- command **cat sys/block/sdb/size -\>** resultado em blocos de **512bytes 209715200**
- como obter em gigabytes:

![Exported image](Exported%20image%2020260318233521-3.png)