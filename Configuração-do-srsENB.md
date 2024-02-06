O srsENB é um componente do srsRAN, que emula a funcionalidade de uma estação base LTE, conhecida como eNodeB (Evolved Node B).

Para configurar o srsENB, você precisa editar os arquivos abaixo, que se encontram na pasta .config/srsran

* enb.conf

  * Altere apenas o MCC e MNC, e adicione o endereço 127.0.1.100 no campo mme_adr
 
![image](https://github.com/IngridPs/Configuracao-de-rede-4G/assets/71459442/d44fa672-3bb0-4a80-bab0-8c477d7f47d6)

* rr.conf

  * No campo cell_list, altere apenas o valor do tac para o mesmo valor inserido no arquivo epc.conf (no nosso caso, 0x0007)

![image](https://github.com/IngridPs/Configuracao-de-rede-4G/assets/71459442/b105aa54-3e6c-4ada-bc60-73d8a8d4893c)

Feito isso, você finalizou as configurações necessárias. Prossiga para a [criação da APN](https://github.com/IngridPs/Configuracao-de-rede-4G/wiki/Cria%C3%A7%C3%A3o-de-APN)