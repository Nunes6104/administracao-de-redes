Informam o sistema de como o disco está dividido em partições e onde começa o SO, organizar dados num disco (HD,SSD…)
 
command **sudo parted /dev/sda print** -\> verifica o tipo do disco

![Exported image](Exported%20image%2020260318233645-0.png)  

|   |   |   |
|---|---|---|
||**MBR - Master Boot Record**|**GPT - GUID Partition Table**|
|**Vantagens**|- **alta compatibilidade** com sistemas **BIOS**<br>- funciona em praticamente qualquer computador|- suporta discos sup a 2TB e 128 + partições<br>- verificação de **integridade (CRC32)**<br>- **necessário UEFI** para boot|
|**Limitações**  <br>**Desvantagens**|- suporta discos até 2TB<br>- sem verificação de integridade/ mais vulnerável a corrupção|- incompatível com BIOS muito antigos<br>- nem todos os SO antigos "entendem" GPT|
||fica nos primeiros 512bytes do disco, com código do boot pequeno  <br>com até 4 partições primárias|sucessor moderno do MBR, parte do padrão UEFI  <br>usa **identificadores únicos (GUIDs)** para cada partição,  <br>**armazena tabelas de partições no inicio e fim do disco(cópia de segurança)**|
||![Exported image](Exported%20image%2020260318233646-1.png)|![Exported image](Exported%20image%2020260318233648-2.png)|