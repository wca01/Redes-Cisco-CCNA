# 13.1.10 — Packet Tracer: Configurando uma rede sem fio

## Objetivo

Configurar um roteador sem fio e um ponto de acesso (AP) para conectar dispositivos cabeados e sem fio, fornecer endereçamento IPv4 por DHCP e permitir a comunicação com a rede externa.

Neste laboratório são praticadas as seguintes atividades:

- Conectar e acessar a interface de gerenciamento de um roteador sem fio.
- Configurar a interface Internet do roteador.
- Configurar SSID, canal e segurança da rede Wi-Fi.
- Conectar clientes sem fio ao roteador e ao ponto de acesso.
- Alterar a senha administrativa e a rede LAN/DHCP.
- Renovar os endereços IP dos clientes após a alteração da rede.

## Arquivos do laboratório

| Arquivo | Descrição |
|---|---|
| `13.1.10-packet-tracer-configurar-rede-sem-fio.pkt` | Projeto editável do Cisco Packet Tracer. |
| `README.md` | Documentação, parâmetros e roteiro de execução. |

## Topologia e dispositivos

A atividade utiliza os seguintes equipamentos:

- **Admin:** computador cabeado usado para administrar o roteador.
- **WR:** roteador sem fio, que também funciona como switch para os dispositivos da LAN.
- **Laptop1 e Laptop2:** clientes Wi-Fi.
- **AP:** ponto de acesso conectado ao WR por Ethernet, utilizado para ampliar a cobertura sem fio.
- **Laptop3:** cliente sem fio utilizado na validação do ponto de acesso.
- **Servidor `www.cisco.pka`:** destino usado para testar a conectividade.

## 1. Conectar e acessar o roteador sem fio

1. Conecte `Admin FastEthernet0` a uma porta Ethernet disponível do WR usando cabo **Copper Straight-Through**.
2. Em `Admin > Desktop > IP Configuration`, selecione **DHCP**.
3. Registre os dados recebidos pelo computador:

   | Parâmetro | Resultado |
   |---|---|
   | Endereço IPv4 do Admin | `PREENCHER` |
   | Máscara de sub-rede | `PREENCHER` |
   | Gateway padrão | `PREENCHER` |

4. Em `Admin > Desktop > Web Browser`, acesse `http://192.168.0.1`.
5. Faça login com o usuário e a senha padrão `admin` / `admin` (credenciais do cenário de laboratório).
6. Em **Setup > Basic Setup**, observe o intervalo do servidor DHCP e confira se o endereço do Admin pertence a esse intervalo.

> O DHCP normalmente está habilitado na LAN do roteador. O endereço recebido pelo Admin pode variar dentro do intervalo disponibilizado pelo servidor DHCP.

## 2. Configurar a interface Internet do WR

Em **Setup > Basic Setup**, altere o método de configuração da Internet de **Automatic Configuration – DHCP** para **Static IP** e informe:

| Parâmetro | Valor |
|---|---|
| Internet IP Address | `209.165.200.225` |
| Subnet Mask | `255.255.255.252` |
| Default Gateway | `209.165.200.226` |
| DNS Server | `209.165.201.1` |

Clique em **Save Settings**. Aguarde a convergência da rede e teste o acesso ao servidor `www.cisco.pka` pelo navegador do Admin.

## 3. Configurar a rede Wi-Fi de 2,4 GHz

A atividade configura somente a faixa de **2,4 GHz**.

Em **Wireless > Basic Wireless Settings**, configure:

| Parâmetro | Valor |
|---|---|
| Network Name (SSID) | `aCompany` |
| Standard Channel | `6 - 2.437 GHz` |
| Frequência de 5 GHz | Desativada |

Em **Wireless > Wireless Security**, configure:

| Parâmetro | Valor |
|---|---|
| Security Mode | `WPA2 Personal` |
| Encryption | `AES` |
| Passphrase | `Cisco123!` |

Salve as configurações.

### Conectar Laptop1 e Laptop2

Para cada laptop:

1. Acesse `Desktop > PC Wireless`.
2. Na guia **Connect**, atualize a lista de redes, se necessário.
3. Selecione o SSID `aCompany`.
4. Informe a chave pré-compartilhada `Cisco123!` e conecte.
5. Abra o navegador e teste `www.cisco.pka`.

## 4. Adicionar e configurar o ponto de acesso (AP)

1. Conecte a **Port 0** do AP a uma porta Ethernet disponível do WR usando cabo **Copper Straight-Through**.
2. Abra `AP > Config > INTERFACE > Port 1`.
3. Configure a interface sem fio:

| Parâmetro | Valor |
|---|---|
| SSID | `TFTP` |
| Segurança | `WPA2-PSK` |
| Senha | `Cisco123!` |
| Criptografia | `AES` |

4. No Laptop3, acesse `Desktop > PC Wireless`.
5. Na guia **Connect**, atualize a lista e selecione a rede `aCompany` indicada no roteiro como a de sinal mais forte (Canal 1).
6. Conecte e teste o acesso a `www.cisco.pka`.

> **Atenção:** o roteiro informa SSID `TFTP` na configuração da Port 1 do AP e, na etapa de conexão do Laptop3, orienta selecionar `aCompany`. Confira o comportamento no arquivo `.pkt` e registre o resultado observado. Não altere silenciosamente essa diferença na documentação.

## 5. Tarefas administrativas

### Alterar a senha de gerenciamento do WR

1. Acesse novamente `http://192.168.0.1`.
2. Entre em **Administration > Management**.
3. Altere **Router Password** para `cisco`.
4. Salve as configurações e autentique-se novamente com usuário `admin` e a nova senha.

### Alterar a rede LAN e o intervalo DHCP

Em **Setup > Basic Setup > Network Setup**, altere:

| Parâmetro | Valor |
|---|---|
| Router IP | `192.168.50.1` |
| Rede LAN | `192.168.50.0/24` |
| Início do pool DHCP | `192.168.50.100` |
| Quantidade de endereços disponíveis | `50` |
| DNS Server distribuído por DHCP | `209.165.201.1` |

Salve as configurações. A interface web poderá apresentar **Request Timeout**, pois o endereço de gerenciamento do roteador mudou e o Admin ainda pode estar usando as informações IP antigas.

### Renovar o endereço IP do Admin

1. Feche o navegador do Admin.
2. Acesse `Admin > Desktop > Command Prompt`.
3. Execute:

```text
ipconfig /renew
```

4. Registre as novas informações:

| Parâmetro | Resultado |
|---|---|
| Endereço IPv4 do Admin | `PREENCHER` |
| Máscara de sub-rede | `PREENCHER` |
| Gateway padrão | `PREENCHER` |
| Servidor DNS | `PREENCHER` |

5. Teste novamente o acesso a `www.cisco.pka`.
6. Renove também os endereços IP dos demais laptops e valide a navegação.

## 6. Verificações e resultados

Preencha esta seção depois de executar o arquivo no Packet Tracer.

- [ ] Admin recebeu endereço IPv4 por DHCP.
- [ ] Admin acessou a interface web do WR.
- [ ] Interface Internet do WR recebeu os parâmetros estáticos definidos.
- [ ] Admin acessou `www.cisco.pka`.
- [ ] SSID `aCompany` foi configurado em 2,4 GHz, canal 6.
- [ ] Segurança WPA2 Personal com AES foi aplicada.
- [ ] Laptop1 e Laptop2 conectaram-se à rede sem fio.
- [ ] AP foi conectado ao WR e configurado.
- [ ] Laptop3 conectou-se conforme o comportamento observado no cenário.
- [ ] Senha administrativa do WR foi alterada.
- [ ] Rede LAN foi alterada para `192.168.50.0/24`.
- [ ] Clientes renovaram seus endereços IP.
- [ ] Clientes mantiveram conectividade com `www.cisco.pka`.

### Perguntas do roteiro

**1. O endereço IP do Admin está dentro do intervalo DHCP? Isso é esperado? Explique.**

Resposta: `PREENCHER APÓS A EXECUÇÃO`.

**2. Por que o navegador apresenta Request Timeout depois da alteração do endereço LAN do roteador?**

Resposta: `PREENCHER APÓS A EXECUÇÃO`.

**3. Quais são as novas informações IP recebidas pelo Admin após `ipconfig /renew`?**

Resposta: `PREENCHER APÓS A EXECUÇÃO`.

**4. Por que o Laptop1 aparece conectado ao AP em vez do WR?**

Resposta: `PREENCHER APÓS A EXECUÇÃO`.

## Conceitos praticados

- **DHCP:** distribuição automática de endereço IPv4, máscara, gateway e DNS aos clientes.
- **SSID:** nome que identifica uma rede sem fio.
- **WPA2-Personal / PSK:** mecanismo de autenticação Wi-Fi baseado em chave pré-compartilhada.
- **AES:** algoritmo de criptografia utilizado na configuração de segurança sem fio.
- **Canal Wi-Fi:** divisão do espectro utilizada para comunicação entre clientes e ponto de acesso.
- **Ponto de acesso (AP):** conecta clientes sem fio à rede local cabeada e amplia a cobertura WLAN.
- **Gateway padrão:** endereço do roteador usado para alcançar redes externas.
- **Renovação DHCP:** solicitação de uma nova configuração IP ao servidor DHCP.

## Como executar

1. Abra o Cisco Packet Tracer.
2. Selecione **File > Open**.
3. Abra `13.1.10-packet-tracer-configurar-rede-sem-fio.pkt`.
4. Execute as etapas deste documento e complete os campos de resultados.

## Referência

Laboratório Cisco Networking Academy: **Packet Tracer - Configurando uma rede sem fio**, atividade 13.1.10.
