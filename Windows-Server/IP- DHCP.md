**Endereço IP**

- IPv4 é um endereço de 32bits representado

![Exported image](Exported%20image%2020260318233314-0.png)

- cada valor varia de 0 a 255
- como consistem em sistemas de 32bits, usamos um sistema decimal de pontos

![Exported image](Exported%20image%2020260318233315-1.png)

**Máscara de Sub-rede**

- ou divisão da rede em partes mais pequenas - é utilizada para **facilitar a manutenção da rede**
- embora tenha muitos benefícios, a sub-rede **requer hardware adicional** (por exemplo, routers) o que implica custos adicionais de implementação
- **Benefícios:**
    - manutenção mais fácil
    - segurança de rede avançada para que um sub-rede não possa aceder a outra
    - tráfego de rede reduzido
    - ao usarmos sub-redes, não precisamos adquirir endereços de IP adicionais aos ISPs
- dispositivos da rede **calculam o endereço da rede para posicionar um IP numa rede**
- máscara de sub-rede permite **identificação de porção de rede e de host do IP**, desta forma é possível quantificar o número de hosts que a rede poderá conter
- todos os bits da máscara com **valor 1, correspondem à porção de rede**, os bits marcados com **0 correspondem à porção do host**
- os bits da rede são marcados da esquerda para a direita de forma sequencial sem alternância
 
- quando 2 dispositivos comunicam, o dispositivo de **origem determina** se o dispositivo de **destino se encontra na mesma rede**
- dispositivos usam os valores binários do IP e da máscara **executam, bit a bit, um AND lógico**
- o resultado obtido é o endereço da conta, **todos os dispositivos cujo AND lógico,** entre o seu IP e a máscara de sub-rede, obtenha o mesmo **endereço da rede**, como resultado, estão **na mesma rede**
 
**DHCP (Dynamic Host Configuration Protocol)**

- existem duas formas de obter um IP
    - estático / dinâmico
- IP dinâmico é atribuido automaticamente como resposta a um pedido feito pelo dispositivo

![Exported image](Exported%20image%2020260318233317-2.png)  

- para configurar o serviço dhcp, necessitamos de ter em conta:
    - IP estático no servidor onde vai ser instalado
    - autorizar o servidor DHCP no Active Directory
    - configuração de um scope IPv4
    - gerir reservas, exclusões e Lease Duration

![Exported image](Exported%20image%2020260318233318-3.png)

- o **failover do DHCP** fornece um método para que dois servidores DHCP comuniquem entre si
- dependendo da configuração, o failover pode fornecer redundância e balanceamento de carga, **partilhando um ou mais pools entre dois ou mais servidores DHCP**, conhecido como **failover peers**

![Exported image](Exported%20image%2020260318233319-4.png)