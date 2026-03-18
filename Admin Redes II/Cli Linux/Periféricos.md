- **lspci** -\> lista todos os **dispositivos PCI**(Peripheral Component Interconnect) ligados ao sistema

![Exported image](Exported%20image%2020260318233506-0.png)

Mais formas de utilização

- **lspci -v -\>** mostrar info detalhada (v = verbose ou vv ou ainda vvv)
- **lspci -nn -\>** mostra ids dos fabricantes e dispositivos (muito util para drivers)
- **lspci -k -\>** mostra quais drivers estão a ser usados por cada dispositivo
- **lspci -tv -\>** mostra árvore de dispositivos PCI (modo hierárquico)

Para verificar com filtros

- **lspci | grep -i vga -\>** filtra PCI para mostrar GPU
- **lspci | grep -i network -\>** filtra PCI para mostrar Placa de Rede
- **lspci -vnn -\>** ver informação completa de todos os dispositivos
 
Para USB

- **lsusb -\>** listar todos os dispositivos usb ligados ao sistema

![Exported image](Exported%20image%2020260318233511-1.png)

Mais formas de utilização/ Para verificar com filtros

- **lsusb -v -\>** ver com mais detalhe
- **lsusb -t -\>** mostrar árvore hierárquica
- **lsusb | grep -i sandisk -\>** filtrar por palavra-chave
- **lsusb | grep -i storage -\>** ver se uma pen foi reconhecida
- **lsusb | grep -i audio -\>** ver o id de uma placa de som USB
- **lsusb -v | less -\>** ver todos os dispositivos e procurar drivers
 **PCI** interface padrão que liga **componentes de hardware ao computador,** como ex (GPU, Placa de som, Placa de Rede, controlador SATA, NVMe, USB)

![Exported image](Exported%20image%2020260318233512-2.png) ![Exported image](Exported%20image%2020260318233513-3.png)