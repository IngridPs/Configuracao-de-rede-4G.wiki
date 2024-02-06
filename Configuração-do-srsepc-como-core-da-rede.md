### Introdução ao srsepc

O core de uma rede se refere à parte central da infraestrutura de rede que desempenha um papel crítico na roteamento, comutação e encaminhamento de dados. 
Nesse contexto, o SRS EPC (Evolved Packet Core) é um componente essencial em uma rede 4G (LTE) que desempenha um papel fundamental na gestão do tráfego de dados, voz e outros serviços. No contexto do srsRAN, você pode configurar o srsEPC como o núcleo (core) da sua rede 4G para fornecer as funcionalidades principais do EPC.

### Configuração dos arquivos do srsRAN

Para configurar o srsepc como core da sua rede, você precisará editar alguns parâmetros dos arquivos do srsRAN, de acordo com as especificações do seu cartão SIM e seu UE. Abaixo, descreveremos o nome de cada arquivo e o que deve ser modificado.

> Obs: para localizar um arquivo em seu PC, você pode utilizar o comando locate + nome_do_arquivo. Além disso, para fazer a modificação do arquivo, você pode utilizar nano + nome_do_arquivo.

Os arquivos descritos abaixo estão na pasta .config/srsran/

* user_db.csv (HSS)

  * 3° parâmetro: IMSI do seu cartão SIM
  * 4° parâmetro: K (informação do cartão SIM)
  * 6° parâmetro: Opc (informação do cartão SIM)
 
![image](https://github.com/IngridPs/Configuracao-de-rede-4G/assets/71459442/48994c20-c149-478e-836c-aba2fc4018fe)


* epc.conf

  * No campo [mme]:
    * Insira o valor 0x0007 no campo tac
    * Insira o MCC e MNC do seu cartão SIM
    * Insira o endereço 127.0.1.100 no campo mme_bind_addr
    * Nomeie a sua apn (guarde este nome, pois será utilizado posteriormente)

![image](https://github.com/IngridPs/Configuracao-de-rede-4G/assets/71459442/c7d2d280-39f4-412f-8241-bdc9ba08df55)


[Próximo passo - configuração do srsUE](https://github.com/IngridPs/Configuracao-de-rede-4G/wiki/Configura%C3%A7%C3%A3o-do-srsUE)
