Para acessar a internet, você precisa criar uma máscara para acessar sua rede. Siga os próximos passos para criar esta máscara.

### Identificando a interface do seu dispositivo

Primeiramente, é necessário identificar a interface do seu dispositivo. Para isso, execute os comandos abaixo para verificar todas as interfaces de rede:

> apt install net-tools\
  ifconfig

![image](https://github.com/IngridPs/Configuracao-de-rede-4G/assets/71459442/65fe8e33-b9cf-481d-a8ad-476cd0886313)

Obs: a interface a ser escolhida demonstrará tráfego de dados

Após identificar o nome da sua interface (no nosso caso, eno1), execute o seguinte comando:

>  ./srsepc_if_masq.sh + a interface correspondente


[Próximo passo](https://github.com/IngridPs/Configuracao-de-rede-4G/wiki/Execu%C3%A7%C3%A3o-dos-bin%C3%A1rios-utilizando-a-rede-configurada-pelo-srsRAN)

