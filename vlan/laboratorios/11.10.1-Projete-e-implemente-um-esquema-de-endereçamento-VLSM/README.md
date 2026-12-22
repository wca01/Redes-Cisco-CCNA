# Packet Tracer – Projete e implemente um esquema de endereçamento VLSM

## 1. Objetivo

Projetar e implementar um esquema de endereçamento IPv4 utilizando VLSM (Variable Length Subnet Mask), com base em uma rede `192.168.203.0/24` e nos requisitos de hosts apresentados no laboratório.

O objetivo é configurar o endereçamento IP em roteadores, switches e computadores, verificando a conectividade entre as redes.

## 2. Conceitos praticados

- VLSM (Variable Length Subnet Mask).

- Sub-redes IPv4 e CIDR.

- Máscaras de sub-rede.

- Endereço de rede e broadcast.

- Endereços IP utilizáveis.

- Configuração de interfaces em roteadores.

- Endereçamento de gerenciamento de switches.

- Gateway padrão.

- Testes de conectividade com ICMP (ping).



## 3. Requisitos de endereçamento

Rede disponibilizada: `192.168.203.0/24`

| Rede          | Quantidade de hosts |
| ------------- | ------------------- |
| ES-1 LAN      | 8                   |
| ES-2 LAN      | 19                  |
| WS-1 LAN      | 21                  |
| WS-2 LAN      | 32                  |
| East–West WAN | 2                   |

## 4. Planejamento VLSM

As sub-redes foram distribuídas da maior para a menor necessidade de endereços, utilizando blocos contíguos e evitando desperdício de espaço.

| Descrição da sub-rede | Hosts necessários | Endereço de rede/CIDR | Máscara         | Primeiro host utilizável | Último host utilizável | Broadcast       |
| --------------------- | ----------------- | --------------------- | --------------- | ------------------------ | ---------------------- | --------------- |
| WS-2 LAN              | 32                | 192.168.203.0/26      | 255.255.255.192 | 192.168.203.1            | 192.168.203.62         | 192.168.203.63  |
| WS-1 LAN              | 21                | 192.168.203.64/27     | 255.255.255.224 | 192.168.203.65           | 192.168.203.94         | 192.168.203.95  |
| ES-2 LAN              | 19                | 192.168.203.96/27     | 255.255.255.224 | 192.168.203.97           | 192.168.203.126        | 192.168.203.127 |
| ES-1 LAN              | 8                 | 192.168.203.128/28    | 255.255.255.240 | 192.168.203.129          | 192.168.203.142        | 192.168.203.143 |
| East–West WAN         | 2                 | 192.168.203.144/30    | 255.255.255.252 | 192.168.203.145          | 192.168.203.146        | 192.168.203.147 |

## 5. Tabela de endereçamento dos dispositivos

Considerando a associação das interfaces às LANs conforme a topologia:

| Dispositivo | Interface | Endereço IP     | Máscara         | Gateway padrão  |
| ----------- | --------- | --------------- | --------------- | --------------- |
| East        | G0/0      | 192.168.203.129 | 255.255.255.240 | N/D             |
| East        | G0/1      | 192.168.203.97  | 255.255.255.224 | N/D             |
| East        | S0/0/0    | 192.168.203.145 | 255.255.255.252 | N/D             |
| West        | G0/0      | 192.168.203.65  | 255.255.255.224 | N/D             |
| West        | G0/1      | 192.168.203.1   | 255.255.255.192 | N/D             |
| West        | S0/0/0    | 192.168.203.146 | 255.255.255.252 | N/D             |
| ES-1        | VLAN 1    | 192.168.203.130 | 255.255.255.240 | 192.168.203.129 |
| ES-2        | VLAN 1    | 192.168.203.98  | 255.255.255.224 | 192.168.203.97  |
| WS-1        | VLAN 1    | 192.168.203.66  | 255.255.255.224 | 192.168.203.65  |
| WS-2        | VLAN 1    | 192.168.203.2   | 255.255.255.192 | 192.168.203.1   |
| E1-22       | NIC       | 192.168.203.142 | 255.255.255.240 | 192.168.203.129 |
| E2-47       | NIC       | 192.168.203.126 | 255.255.255.224 | 192.168.203.97  |
| W1-201      | NIC       | 192.168.203.94  | 255.255.255.224 | 192.168.203.65  |
| W2-87       | NIC       | 192.168.203.62  | 255.255.255.192 | 192.168.203.1   |

**Critério de distribuição:**

- Roteadores East: primeiro endereço utilizável nas duas LANs e na WAN.

- Roteador West: primeiro endereço utilizável nas duas LANs e último endereço utilizável na WAN.

- Switches: segundo endereço utilizável de cada LAN.

- Computadores: último endereço utilizável de cada LAN.



**Topologia**



![11.10.1-map.png](.\\arquivos\\11.10.1-map.png)

## 6. Configuração dos dispositivos

### Roteadores

Configurar os endereços IP nas interfaces correspondentes, habilitando-as com `no shutdown`.

Exemplo de configuração da interface:

```
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.203.129 255.255.255.240
no shutdown
exit
```

Configurar as demais interfaces conforme a tabela de endereçamento.

### Switches

Configurar o endereço IP de gerenciamento na interface VLAN 1 e o gateway padrão.

Exemplo para ES-1:

```
enable
configure terminal
interface vlan 1
ip address 192.168.203.130 255.255.255.240
no shutdown
ip default-gateway 192.168.203.129
exit
```

Repetir o procedimento nos demais switches, utilizando os endereços definidos na tabela.

### Computadores

Configurar manualmente os seguintes parâmetros nas interfaces NIC:

- Endereço IP.

- Máscara de sub-rede.

- Gateway padrão.

Utilizar os valores definidos na tabela de endereçamento.

## 7. Verificação e testes

Após configurar os dispositivos, executar os comandos de verificação.

### Nos roteadores

```
show ip interface brief
show ip route
show running-config
```

### Nos switches

```
show ip interface brief
show running-config
```

### Nos computadores

Verificar a configuração IP:

```
ipconfig
```

Testar a conectividade utilizando:

```
ping 192.168.203.129
```

Realizar testes entre computadores de LANs diferentes e verificar o acesso aos endereços de gerenciamento dos switches.

## 8. Resultados

Registrar os resultados dos testes realizados:

- [x] Interfaces dos roteadores configuradas e ativas.

- [x] Endereçamento dos switches configurado.

- [x] Endereçamento dos computadores configurado.

- [x] Comunicação entre hosts da mesma LAN.

- [x] Comunicação entre hosts de LANs diferentes.

- [x] Acesso remoto às interfaces de gerenciamento dos switches.

- [x] Conectividade entre os roteadores.

## 9. Conhecimentos adquiridos

- Planejamento de endereçamento IPv4 utilizando VLSM.

- Dimensionamento de sub-redes conforme a quantidade de hosts.

- Identificação de endereços de rede, broadcast e hosts utilizáveis.

- Distribuição eficiente de endereços IP.

- Configuração de interfaces em roteadores e switches.

- Verificação e solução de problemas de conectividade.





**Laboratório:** Packet Tracer – Projete e implemente um esquema de endereçamento VLSM  
**Área de estudo:** Cisco CCNA – Endereçamento IPv4


