Para a configuração da rede LTE, será necessário inserir algumas informações referentes ao cartão SIM. Para obter essas informações, você pode consultar o site do fabricante, com as especificações que vieram na compra do seu cartão.

Caso seja necessário, é possível alterar os dados do seu cartão da seguinte forma:

* Instale as dependências
> $ sudo apt-get install pcscd pcsc-tools libccid libpcsclite-dev python3-pyscard

* Conecte o leitor de cartão SIM ao seu computador e insira o cartão SIM programável no leitor.
* Verifique o status da conexão digitando o seguinte comando:
> $ pcsc_scan
PC/SC device scanner
V 1.5.2 (c) 2001-2017, Ludovic Rousseau <ludovic.rousseau@free.fr>
Using reader plug'n play mechanism
Scanning present readers...
0: HID Global OMNIKEY 3x21 Smart Card Reader [OMNIKEY 3x21 Smart Card Reader] 00

Sun May 26 14:26:12 2019
 Reader 0: HID Global OMNIKEY 3x21 Smart Card Reader [OMNIKEY 3x21 Smart Card Re
  Card state: Card inserted,
  ATR: 3B 9F 96 80 1F C7 80 31 A0 73 BE 21 13 67 43 20 07 18 00 00 01 A5
...
