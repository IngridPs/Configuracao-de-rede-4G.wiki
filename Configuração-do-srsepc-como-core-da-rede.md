### Introdução ao srsepc

O core de uma rede se refere à parte central da infraestrutura de rede que desempenha um papel crítico na roteamento, comutação e encaminhamento de dados. 
Nesse contexto, o SRS EPC (Evolved Packet Core) é um componente essencial em uma rede 4G (LTE) que desempenha um papel fundamental na gestão do tráfego de dados, voz e outros serviços. No contexto do srsRAN, você pode configurar o srsEPC como o núcleo (core) da sua rede 4G para fornecer as funcionalidades principais do EPC.

### Configuração dos arquivos do srsRAN

Para configurar o srsepc como core da sua rede, você precisará alterar alguns parâmetros dos arquivos do srsRAN, de acordo com as especificações do seu cartão SIM e seu UE. Abaixo, descreveremos o nome de cada arquivo e o que deve ser modificado.

> Obs: para localizar um arquivo em seu PC, você pode utilizar o comando locate + nome_do_arquivo. Além disso, para fazer a modificação do arquivo, você pode utilizar nano + nome_do_arquivo.

Os arquivos descritos abaixo estão na pasta .config/srsran/

* user_db.csv

  * 3° parâmetro: IMSI do seu cartão SIM
  * 4° parâmetro: K (informação do cartão SIM)
  * 6° parâmetro: Opc (informação do cartão SIM)
 
![image](https://github.com/IngridPs/Configuracao-de-rede-4G/assets/71459442/48994c20-c149-478e-836c-aba2fc4018fe)


* ue.conf

  * No campo [usim], altere as informações: IMSI, K, Opc, e adicione o imei do slot no qual foi inserido o cartão SIM no seu UE.

![image](https://github.com/IngridPs/Configuracao-de-rede-4G/assets/71459442/a0c25fcf-0f61-42a3-b5bd-66ca6d3ea5e9)

* epc.conf

  * No campo [mme]:
    * Insira o valor 0x0007 no campo tac
    * Insira o MCC e MNC do seu cartão SIM
    * Insira o endereço 127.0.1.100 no campo mme_bind_addr
    * Nomeie a sua apn (guarde este nome, pois será utilizado posteriormente)

![image](https://github.com/IngridPs/Configuracao-de-rede-4G/assets/71459442/c7d2d280-39f4-412f-8241-bdc9ba08df55)

* enb.conf

  * Altere apenas o MCC e MNC, e adicione o endereço 127.0.1.100 no campo mme_adr
 
![image](https://github.com/IngridPs/Configuracao-de-rede-4G/assets/71459442/d44fa672-3bb0-4a80-bab0-8c477d7f47d6)

* rr.conf

  * No campo cell_list, altere apenas o valor do tac para o mesmo valor inserido no arquivo epc.conf (no nosso caso, 0x0007)

![image](https://github.com/IngridPs/Configuracao-de-rede-4G/assets/71459442/b105aa54-3e6c-4ada-bc60-73d8a8d4893c)


[Próximo passo](https://github.com/IngridPs/Configuracao-de-rede-4G/wiki/Cria%C3%A7%C3%A3o-de-m%C3%A1scara-para-usar-a-rede)
