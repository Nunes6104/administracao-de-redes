**Boot**

![Exported image](Exported%20image%2020260318233634-0.png)  

|   |   |
|---|---|
|**BIOS**|**UEFI**|
|**firmware antigo**, carrega o primeiro setor do disco (MBR)|substitui o BIOS, com **funcionalidades modernas**|
|quando boot arranca em modo legacy (BIOS), o comando abaixo deverá mostrar algo como:<br><br>  <br><br>**ls: cannot access '/sys/firmware/efi': No such file or directory**|quando boot arranca com UEFI, o comando abaixo deverá mostrar algo como:<br><br>  <br><br>**config_table efivars esrt fw_platform_size runtime runtime-map systab vars**|

command **ls /sys/firmware/efi**