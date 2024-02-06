O srsUE é um componente do software srsRAN, que emula o lado do equipamento do usuário (UE) de uma rede LTE, que em termos práticos seria o dispositivo móvel utilizado por um assinante.

Para configurar o srsUE, você precisa editar o arquivo ue.conf, que se encontra na pasta .config/srsran/

* ue.conf

  * No campo [usim], altere as informações: IMSI, K, Opc, e adicione o imei do slot no qual foi inserido o cartão SIM no seu UE.
  * O IMEI (International Mobile Equipment Identity) é um número único que identifica cada dispositivo móvel, como um smartphone ou tablet, que utiliza redes celulares. Cada aparelho possui um IMEI exclusivo, que é utilizado globalmente para identificar o dispositivo. O IMEI geralmente consiste em 15 dígitos e é atribuído pelo fabricante do dispositivo.
  * Exemplo de IMEI: 86 543210 987654 3

> Essa informação é referente ao slot em que você inserir o cartão SIM em seu dispositivo. Para identificar o IMEI do seu dispositivo, vá em configurações e pesquise por "IMEI". Sua busca retornará o IMEI correspondente a cada slot do seu dispositivo. 

![image](https://github.com/IngridPs/Configuracao-de-rede-4G/assets/71459442/a0c25fcf-0f61-42a3-b5bd-66ca6d3ea5e9)

[Próximo passo - configuração dao srsENB](https://github.com/IngridPs/Configuracao-de-rede-4G/wiki/Configura%C3%A7%C3%A3o-do-srsENB)