**rep oficial** -\> mantido pela distribuição

- testados para garantir compatibilidade e segurança
- atualizados regularmente
- pkg do tipo (main, universe, multiverse)  
**não oficial** -\> mantido por terceiros

- **PPAs (Personal Packages Archive) - Ubuntu/Debian**
    - adicionados manualmente
- **Rep Extra em Red Hat/Rocky**
    - EPEL (Extra Packages for Enterprise Linux)
        - sudo dnf install epel-release
    - RPM Fusion (para drivers proprietários e codecs multimedia)
        - sudo dnf install [https://download1.rpmfusion.org/free/el/rpmfusion-free-release-8.noarch.rpm](https://download1.rpmfusion.org/free/el/rpmfusion-free-release-8.noarch.rpm)

sudo add-apt-repository ppa:obsproject/obs-studio  
sudo apt update