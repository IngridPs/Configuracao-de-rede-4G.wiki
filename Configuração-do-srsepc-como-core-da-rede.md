### Introdução ao srsepc

O core de uma rede se refere à parte central da infraestrutura de rede que desempenha um papel crítico na roteamento, comutação e encaminhamento de dados. 
Nesse contexto, o SRS EPC (Evolved Packet Core) é um componente essencial em uma rede 4G (LTE) que desempenha um papel fundamental na gestão do tráfego de dados, voz e outros serviços. No contexto do srsRAN, você pode configurar o srsEPC como o núcleo (core) da sua rede 4G para fornecer as funcionalidades principais do EPC.

### Conhecendo os dados utilizados nas próximas configurações

No próximo passo, serão mencionadas siglas que podem não ser do seu conhecimento. Por esse motivo, esta sessão é dedicada à explicação dos dados do cartão SIM que serão utilizados nessas configurações, além de contem exemplos para que você saiba identificá-los.

* IMSI

  * IMSI é a sigla para "International Mobile Subscriber Identity" (Identidade Internacional do Assinante Móvel). É um número único que identifica cada usuário de uma rede celular em todo o mundo. O IMSI é armazenado em um cartão SIM (Subscriber Identity Module) e consiste em até 15 dígitos.
    * A estrutura do IMSI é a seguinte:

      * MCC (Mobile Country Code) - Os primeiros 3 dígitos do IMSI que identificam o país de origem do assinante. Cada país tem um ou mais códigos MCC designados.
      * MNC (Mobile Network Code) - Os próximos 2 ou 3 dígitos após o MCC, que identificam a rede móvel específica à qual o assinante pertence. Em alguns países, o MNC pode ter 2 dígitos, enquanto em outros pode ter 3 dígitos.
      * MSIN (Mobile Subscriber Identification Number) - Os dígitos restantes representam o número de identificação do assinante dentro da rede móvel e são atribuídos pela operadora de telefonia móvel. 
    * Exemplo de IMSI: 310789012345302

* K
  * o "K" geralmente se refere à "Ki", que é a Chave de Autenticação Individual. Esta é uma chave secreta utilizada para autenticar o assinante na rede de telefonia móvel. O Ki é um número secreto que é usado em conjunto com o IMSI (Identidade Internacional do Assinante Móvel) para identificar e autenticar um assinante na rede. Esse valor é dado do cartão SIM.
  * Exemplo de K: 82E9053A1882085FF2C020359938DAE9

* OPc
  * O OPc (Operator variant algorithm Configuration) é um valor derivado usado em redes de telefonia móvel como parte do processo de autenticação e criptografia. Ele é gerado a partir da chave de autenticação original OP (Operator Personalization) e é usado em conjunto com a chave de autenticação individual Ki para autenticar um assinante na rede. Esse valor é um dado do cartão SIM.
  * Exemplo de OPc: BFD5771AAF4F6728E9BC6EF2C2533BDB

* IMEI
  * O IMEI (International Mobile Equipment Identity) é um número único que identifica cada dispositivo móvel, como um smartphone ou tablet, que utiliza redes celulares. Cada aparelho possui um IMEI exclusivo, que é utilizado globalmente para identificar o dispositivo. O IMEI geralmente consiste em 15 dígitos e é atribuído pelo fabricante do dispositivo.
  * Exemplo de IMEI: 86 543210 987654 3

> Essa informação é referente ao slot em que você inserir o cartão SIM em seu dispositivo. Para identificar o IMEI do seu dispositivo, vá em configurações e pesquise por "IMEI". Sua busca retornará o IMEI correspondente a cada slot do seu dispositivo. 

Agora, podemos iniciar as configurações dos arquivos.

### Configuração dos arquivos do srsRAN

Para configurar o srsepc como core da sua rede, você precisará editar alguns parâmetros dos arquivos do srsRAN, de acordo com as especificações do seu cartão SIM e seu UE. Abaixo, descreveremos o nome de cada arquivo e o que deve ser modificado.

Os arquivos descritos abaixo estão na pasta .config/srsran/

* user_db.csv (HSS)

  * 3° parâmetro: IMSI do seu cartão SIM
  * 4° parâmetro: K do seu cartão SIM
  * 6° parâmetro: Opc do seu cartão SIM
 
![image](https://github.com/IngridPs/Configuracao-de-rede-4G/assets/71459442/48994c20-c149-478e-836c-aba2fc4018fe)


* epc.conf (MME)

  * No campo [mme]:
    * Insira o valor 0x0007 no campo tac
    * Insira o MCC e MNC do seu cartão SIM
    * Insira o endereço 127.0.1.100 no campo mme_bind_addr
    * Nomeie a sua apn (guarde este nome, pois será utilizado posteriormente)

![image](https://github.com/IngridPs/Configuracao-de-rede-4G/assets/71459442/c7d2d280-39f4-412f-8241-bdc9ba08df55)


[Próximo passo - configuração do srsUE](https://github.com/IngridPs/Configuracao-de-rede-4G/wiki/Configura%C3%A7%C3%A3o-do-srsUE)
