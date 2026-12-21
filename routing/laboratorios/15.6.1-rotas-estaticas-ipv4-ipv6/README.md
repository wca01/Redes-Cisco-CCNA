# 15.6.1 – Packet Tracer: Configurar Rotas Estáticas e Padrão IPv4 e IPv6

## 1. Objetivo

Configurar rotas estáticas, rotas padrão e rotas estáticas flutuantes para IPv4 e IPv6, garantindo conectividade entre as redes LAN internas e um servidor externo.

**Atividades realizadas:**

- Configurar rotas padrão IPv4 e IPv6.
- Configurar rotas estáticas flutuantes para redundância.
- Configurar rotas estáticas para LANs internas.
- Configurar rotas de host IPv4 e IPv6.
- Testar a conectividade e a redundância da rede.

## 2. Conceitos importantes

| Conceito                      | Descrição                                                       |
| ----------------------------- | --------------------------------------------------------------- |
| Rota estática                 | Rota configurada manualmente pelo administrador.                |
| Rota padrão                   | Utilizada quando não existe uma rota específica para o destino. |
| Rota flutuante                | Rota de backup com distância administrativa maior.              |
| Distância administrativa (AD) | Valor utilizado para determinar a preferência entre rotas.      |
| Próximo salto                 | Endereço IP do próximo roteador.                                |
| Interface de saída            | Interface utilizada para encaminhar os pacotes.                 |
| Rota de host                  | Rota específica para um único endereço IP.                      |

**Importante:** As rotas flutuantes utilizam uma distância administrativa maior que a rota principal. Neste laboratório, foi utilizada a distância administrativa 5.

## 3. Topologia e endereçamento

A topologia utiliza três roteadores:

- **Edge_Router:** conecta as LANs internas aos provedores.
- **ISP1:** provedor principal.
- **ISP2:** provedor secundário, utilizado como caminho alternativo.



![15-6-1-map.png](C:\\Users\\wellington.almeida\\Redes-Cisco-CCNA\\routing\\laboratorios\\15.6.1-rotas-estaticas-ipv4-ipv6\\arquivos\\15-6-1-map.png)



### Endereçamento IP

| Dispositivo / Rede  | Endereço IPv4    | Endereço IPv6      |
| ------------------- | ---------------- | ------------------ |
| Edge_Router – ISP1  | 10.10.10.2/30    | 2001:db8:a:1::2/64 |
| Edge_Router – ISP2  | 10.10.10.6/30    | 2001:db8:a:2::2/64 |
| LAN 1               | 192.168.10.16/28 | 2001:db8:1:10::/64 |
| LAN 2               | 192.168.11.32/27 | 2001:db8:1:11::/64 |
| Servidor do cliente | 198.0.0.10       | 2001:db8:f:f::10   |

## 4. Configuração

### Parte 1 – Rotas padrão estáticas e flutuantes IPv4

No roteador Edge_Router, configurar a rota padrão principal pelo ISP1 e a rota alternativa pelo ISP2.

**Rota principal – ISP1:**

```cisco
ip route 0.0.0.0 0.0.0.0 s0/0/0
```

**Rota flutuante – ISP2:**

```cisco
ip route 0.0.0.0 0.0.0.0 s0/0/1 5
```

### Parte 2 – Rotas padrão estáticas e flutuantes IPv6

**Rota principal – ISP1:**

```cisco
ipv6 route ::/0 2001:db8:a:1::1
```

**Rota flutuante – ISP2:**

```cisco
ipv6 route ::/0 2001:db8:a:2::1 5
```

### Parte 3 – Rotas estáticas e flutuantes IPv4 para as LANs internas

No roteador ISP1, configurar as rotas para alcançar as redes LAN através do Edge_Router.

**Rotas principais – próximo salto Edge_Router:**

```cisco
ip route 192.168.10.16 255.255.255.240 10.10.10.2
ip route 192.168.11.32 255.255.255.224 10.10.10.2
```

**Rotas flutuantes – caminho alternativo ISP2:**

```cisco
ip route 192.168.10.16 255.255.255.240 g0/0 5
ip route 192.168.11.32 255.255.255.224 g0/0 5
```

### Parte 4 – Rotas estáticas e flutuantes IPv6 para as LANs internas

No roteador ISP1, configurar as rotas IPv6 para as redes LAN.

**Rotas principais – próximo salto Edge_Router:**

```cisco
ipv6 route 2001:db8:1:10::/64 2001:db8:a:1::2
ipv6 route 2001:db8:1:11::/64 2001:db8:a:1::2
```

**Rotas flutuantes – caminho alternativo ISP2:**

```cisco
ipv6 route 2001:db8:1:10::/64 2001:db8:f:f::2 5
ipv6 route 2001:db8:1:11::/64 2001:db8:f:f::2 5
```

**Resultado esperado:** Os hosts das LANs 1 e 2 devem conseguir alcançar o servidor. Caso o link principal fique indisponível, a rota alternativa deverá manter a conectividade.

### Parte 5 – Configuração de rotas de host

Configurar rotas específicas para alcançar o servidor do cliente.

#### Rotas de host IPv4

No Edge_Router:

**Rota principal – ISP1:**

```cisco
ip route 198.0.0.10 255.255.255.255 s0/0/0
```

**Rota flutuante – ISP2:**

```cisco
ip route 198.0.0.10 255.255.255.255 s0/0/1 5
```

#### Rotas de host IPv6

**Rota principal – ISP1:**

```cisco
ipv6 route 2001:db8:f:f::10/128 2001:db8:a:1::1
```

**Rota flutuante – ISP2:**

```cisco
ipv6 route 2001:db8:f:f::10/128 2001:db8:a:2::1 5
```

## 5. Verificação e testes

Após concluir as configurações, executar os seguintes comandos nos roteadores.

| Comando                     | Finalidade                              |
| --------------------------- | --------------------------------------- |
| `show ip route`             | Visualizar a tabela de roteamento IPv4. |
| `show ipv6 route`           | Visualizar a tabela de roteamento IPv6. |
| `show running-config`       | Verificar as configurações aplicadas.   |
| `show ip interface brief`   | Verificar o estado das interfaces IPv4. |
| `show ipv6 interface brief` | Verificar as interfaces IPv6.           |

### Testes de conectividade

Nos computadores PC-A e PC-B, executar:

**Teste IPv4:**

```cisco
ping 198.0.0.10
```

**Teste IPv6:**

```cisco
ping 2001:db8:f:f::10
```

### Teste de redundância

1. Verificar a conectividade com o servidor utilizando o link principal.
2. Simular a indisponibilidade do link principal.
3. Verificar se a rota flutuante assume o encaminhamento.
4. Repetir os testes de conectividade IPv4 e IPv6.

## 6. Resultado esperado

- Comunicação entre as LANs internas e o servidor externo.
- Utilização do ISP1 como caminho principal.
- Utilização do ISP2 como caminho alternativo.
- Funcionamento das rotas estáticas IPv4 e IPv6.
- Redundância de conectividade por meio das rotas flutuantes.
- Acesso ao servidor específico por meio de rotas de host.

## 7. Aprendizado

Neste laboratório, foram praticados os seguintes conceitos:

- Configuração de rotas estáticas IPv4 e IPv6.
- Configuração de rotas padrão (`0.0.0.0/0` e `::/0`).
- Configuração de rotas estáticas flutuantes.
- Aplicação da distância administrativa para definir prioridades.
- Configuração de rotas de próximo salto e diretamente conectadas.
- Configuração de rotas de host (`/32` IPv4 e `/128` IPv6).
- Implementação de redundância entre dois provedores de Internet.

**Conclusão:** As rotas estáticas flutuantes permitem implementar redundância de roteamento, mantendo a conectividade da rede quando o caminho principal fica indisponível.
