Para a configuração da rede LTE, será necessário inserir algumas informações referentes ao cartão SIM, tais como:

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


Para obter essas informações, você pode consultar o site do fabricante, com as especificações que vieram na compra do seu cartão.

Caso seja necessário, é possível programar o seu cartão SIM e alterar seus dados. Você pode aprender sobre isso no manual do [sysmoUSIM](https://www.sysmocom.de/manuals/sysmousim-manual.pdf) ou na [página oficial do projeto pysim](https://osmocom.org/projects/pysim/wiki).

Feito isso, prossiga para o [próximo passo](https://github.com/IngridPs/Configuracao-de-rede-4G/wiki/Instala%C3%A7%C3%A3o-do-driver-do-USRP)