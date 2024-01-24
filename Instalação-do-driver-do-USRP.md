Para realizar a comunicação entre o seu SDR USRP (Universal Software Radio Peripheral) e os softwares que serão instalados, é necessária a instalação do UHD (USRP Hardware Driver), um driver de software de código aberto fornecido pela Ettus Research para seus dispositivos USRP.

Siga os seguintes passos:

### Instale as dependências

> $ sudo apt-get install autoconf automake build-essential ccache cmake cpufrequtils doxygen ethtool g++ git inetutils-tools libboost-all-dev libncurses5 libncurses5-dev libusb-1.0-0 libusb-1.0-0-dev libusb-dev python3-dev python3-mako python3-numpy python3-requests python3-scipy python3-setuptools python3-ruamel.yaml

### Obtendo o código-fonte

A fonte UHD é armazenada em um repositório git. Para baixá-lo, execute o comando:

> $ git clone https://github.com/EttusResearch/uhd.git

### Instruções de construção e instalação
> cd uhd/host
mkdir build
cd build 
cmake ../ 
make 	
sudo make install
sudo ldconfig 
sudo uhd_usrp_probe

