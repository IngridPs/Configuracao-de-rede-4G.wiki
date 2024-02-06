### Introdução ao srsRAN

Para configurar e gerenciar a nossa rede LTE, utilizaremos o srsRAN, um projeto de software de código aberto que oferece um framework de Rádio de Acesso (RAN) para redes celulares. Essa ferramenta fornece uma plataforma de alta performance, modular e personalizável, que nos permitirá desenvolver e testar a rede.

> Obs: abaixo seguem duas opções de instalação (1 e 2) basta executar somente uma dessas opções para instalar o srsRAN em seu PC.\
> Dica: tente primeiro a instalação disponível no tópico 1. Caso a instalação seja bem-sucedida, ignore o tópico 2.

***

1. Instalação do pacote

O srsRAN 4G pode ser instalado usando pacotes no Ubuntu:

```
sudo add-apt-repository ppa:softwareradiosystems/srsran\
sudo apt-get update\
sudo apt-get install srsran -y
```

Instalações disponíveis para outras distribuições.

* [openSUSE](https://software.opensuse.org/package/srsRAN?search_term=srsran)

* [Arco Linux](https://www.archlinux.org/packages/?q=srsRAN)

* [Debian (Pop OS, Mint, etc.)](https://packages.debian.org/search?suite=default&section=all&arch=any&searchon=names&keywords=srsRAN)


2. Instalação da fonte

Obs: essa foi a opção utilizada na execução dos testes deste tutorial.

Instale as dependências necessárias:

Ubuntu: 

```
sudo apt-get install build-essential cmake libfftw3-dev libmbedtls-dev libboost-program-options-dev libconfig++-dev libsctp-dev
```

Baixe e construa srsRAN_4G

```
git clone https://github.com/srsRAN/srsRAN_4G.git
cd srsRAN_4G
mkdir build
cd build
cmake ../
make
make test
```

Instale srsRAN_4G:

```
sudo make install
srsran_install_configs.sh user
sudo ldconfig
```

Feito isso, prossiga para o [próximo passo](https://github.com/IngridPs/Configuracao-de-rede-4G/wiki/Conhecendo-os-dados-utilizados-nas-pr%C3%B3ximas-configura%C3%A7%C3%B5es)


