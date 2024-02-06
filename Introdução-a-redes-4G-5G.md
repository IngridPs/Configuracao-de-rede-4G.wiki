As redes móveis 4G e 5G são sistemas complexos que permitem comunicação sem fio de alta velocidade entre usuários (UE - Equipamento do Usuário) e a internet. Ambas utilizam uma série de tecnologias para otimizar a transmissão de dados e melhorar a experiência do usuário. 

### 4G (Quarta Geração)

**Componentes Principais:**
1. **UE (Equipamento do Usuário):** Dispositivo móvel do usuário, como um smartphone ou tablet.
2. **Estação Base (eNodeB no 4G):** Responsável pela comunicação sem fio com os dispositivos dos usuários. Ela conecta os UE à rede principal.
3. **EPC (Evolved Packet Core):** Responsável pelo roteamento de dados, autenticação de usuários, e várias outras funções de rede.
   1. Componentes do EPC:
      1. MME (Mobility Management Entity):
           * Gerencia as sessões de sinalização e controla a mobilidade dos usuários na rede.
           * Responsável por funções como rastreamento, seleção de gateways e autenticação de usuários.
      2. SGW (Serving Gateway):
           * Atua como ponto de roteamento e encaminhamento para os dados dos usuários.
           * Responsável pela mobilidade intra-LTE (ou seja, dentro da rede 4G) e interconecta com redes 2G/3G.
      3. PGW (PDN Gateway):
           * Responsável pela conexão com redes externas, como a Internet ou redes corporativas.
           * Executa a alocação de endereços IP para os dispositivos móveis e lida com a filtragem de pacotes.
      4. HSS (Home Subscriber Server):
           * Banco de dados central que contém informações sobre os assinantes.
           * Inclui dados de autenticação e autorização, perfis de serviços e informações de localização.
      5. PCRF (Policy and Charging Rules Function):
           * Define políticas de controle de tráfego e tarifação para os usuários.
           * Permite a personalização de serviços e planos de dados, gerenciando a qualidade do serviço (QoS).
      
**Funcionamento:**
- **Comunicação UE-eNodeB:** Os dispositivos se comunicam com as estações base usando sinais de rádio. A tecnologia MIMO (Multiple Input Multiple Output) é amplamente utilizada para aumentar a velocidade e a eficiência da transmissão.
- **Conectividade com a Internet:** A EPC conecta as estações base à internet. Ela gerencia sessões de dados, mobilidade do usuário, e acessos à rede.
- A Figura 1 ilustra a arquitetura de uma rede 4G.


![image](https://github.com/IngridPs/Configuracao-de-rede-4G/assets/71459442/03b5e125-922d-4482-b2a5-5a8118aabeb5)

Figura 1. Fonte: Hussain et al. 2019

### 5G (Quinta Geração)

**Componentes Principais:**
1. **UE (Equipamento do Usuário):** Semelhante ao 4G, porém com capacidades aprimoradas para suportar velocidades mais altas e latência menor.
2. **Estação Base (gNodeB no 5G):** A evolução da estação base 4G, com tecnologias mais avançadas para suportar uma maior densidade de dispositivos e maior eficiência.
3. **5GC (5G Core):** O núcleo da rede 5G, que oferece funções de rede mais avançadas, como fatiamento de rede (Network Slicing) e melhor suporte para o IoT (Internet of Things).

**Funcionamento:**
- **Comunicação UE-gNodeB:** Além de MIMO, o 5G utiliza tecnologias como beamforming para direcionar os sinais de rádio de forma mais eficiente e aumentar a capacidade da rede.
- **Conectividade com a Internet e Serviços:** O 5GC suporta uma latência muito baixa e altas velocidades de transferência. Ele permite o fatiamento de rede, o que significa criar partes virtuais da rede para diferentes serviços, garantindo que os requisitos de performance sejam atendidos.

***
Em suma, as redes 4G e 5G são estruturas complexas que se baseiam em uma série de tecnologias avançadas para fornecer comunicação sem fio rápida e confiável. A evolução de 4G para 5G traz melhorias significativas em termos de velocidade, capacidade, e eficiência, permitindo novas aplicações e serviços.

[Próximo passo -> Ferramenats necessárias](https://github.com/IngridPs/Configuracao-de-rede-4G/wiki/Ferramentas-necess%C3%A1rias-para-configura%C3%A7%C3%A3o-de-uma-rede-LTE)