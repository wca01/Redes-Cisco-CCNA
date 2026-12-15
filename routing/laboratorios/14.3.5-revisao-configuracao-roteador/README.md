\# 14.3.5 – Packet Tracer: Revisão da Configuração Básica do Roteador



\## Objetivo



Configurar o roteador Cisco R2 utilizando comandos IOS, aplicando conceitos de configuração básica, endereçamento IPv4 e IPv6, segurança de acesso remoto via SSH e verificação da conectividade da rede.



O laboratório também aborda a interpretação das informações de hardware, software, tabela de roteamento e estado das interfaces do roteador.



\## 1. Topologia



A atividade utiliza uma topologia com dois roteadores, computadores e conexão com um ISP.



O roteador R1 e os dispositivos conectados a ele já estão configurados. O objetivo principal é realizar a configuração do R2.



\*\*Dispositivos utilizados:\*\*



\- Roteador Cisco R1.

\- Roteador Cisco R2.

\- Computadores PC1, PC2, PC3 e PC4.

\- Rede ISP.



\## 2. Tabela de endereçamento



\### Roteador R2



| Interface | Endereço IPv4      | Endereço IPv6             | Link-local |

| --------- | ------------------ | ------------------------- | ---------- |

| G0/0/0    | 10.0.4.1/24        | 2001\\:db8\\:acad:4::1/64   | fe80::2\\:a |

| G0/0/1    | 10.0.5.1/24        | 2001\\:db8\\:acad:5::1/64   | fe80::2\\:b |

| S0/1/0    | 10.0.3.2/24        | 2001\\:db8\\:acad:3::2/64   | fe80::1\\:c |

| S0/1/1    | 209.165.200.225/30 | 2001\\:db8\\:feed:224::1/64 | fe80::1\\:d |



\### Computadores



| Dispositivo | IPv4         | Gateway IPv4 | IPv6                     | Gateway IPv6 |

| ----------- | ------------ | ------------ | ------------------------ | ------------ |

| PC3         | 10.0.4.10/24 | 10.0.4.1     | 2001\\:db8\\:acad:4::10/64 | fe80::2\\:a   |

| PC4         | 10.0.5.10/24 | 10.0.5.1     | 2001\\:db8\\:acad:5::10/64 | fe80::2\\:b   |



\## 3. Configuração dos computadores



Configurar manualmente os endereços IPv4 e IPv6 dos computadores PC3 e PC4.



No Packet Tracer:



1\. Acessar o computador.

2\. Abrir Desktop.

3\. Selecionar IP Configuration.

4\. Preencher os endereços IPv4, máscara e gateway.

5\. Configurar o endereço IPv6 e o gateway IPv6.



\## 4. Configuração básica do roteador R2



Acessar o terminal do R2 e entrar no modo privilegiado.



\### 4.1 Configurações iniciais



```cisco

enable

configure terminal

hostname R2

enable secret c1sco1234

ip domain-name ccna-lab.com

no ip domain-lookup

service password-encryption

```



\### 4.2 Configuração de usuário SSH



Criar o usuário SSHAdmin com senha criptografada:



```cisco

username SSHAdmin secret 55Hadm!n

```



Gerar as chaves criptográficas RSA com 1024 bits:



```cisco

crypto key generate rsa modulus 1024

```



Habilitar SSH versão 2:



```cisco

ip ssh version 2

```



\### 4.3 Configuração do console



Configurar senha e tempo de inatividade de seis minutos:



```cisco

line console 0

password cisco

exec-timeout 6 0

login

logging synchronous

exit

```



\### 4.4 Configuração das linhas VTY



Permitir somente conexões SSH e utilizar autenticação pelo banco de usuários local:



```cisco

line vty 0 4

password cisco

transport input ssh

exec-timeout 6 0

login local

exit

```



\### 4.5 Banner de segurança



Configurar uma mensagem de aviso contra acesso não autorizado:



```cisco

banner motd #ACESSO NAO AUTORIZADO PROIBIDO!#

```



\### 4.6 Habilitar roteamento IPv6



```cisco

ipv6 unicast-routing

```



\## 5. Configuração das interfaces



Configurar os endereços IPv4, IPv6, endereços link-local e descrições das quatro interfaces.



\### 5.1 Interface GigabitEthernet 0/0/0



```cisco

interface g0/0/0

description LAN\_PC3

ip address 10.0.4.1 255.255.255.0

ipv6 address 2001:db8:acad:4::1/64

ipv6 address fe80::2:a link-local

no shutdown

exit

```



\### 5.2 Interface GigabitEthernet 0/0/1



```cisco

interface g0/0/1

description LAN\_PC4

ip address 10.0.5.1 255.255.255.0

ipv6 address 2001:db8:acad:5::1/64

ipv6 address fe80::2:b link-local

no shutdown

exit

```



\### 5.3 Interface Serial 0/1/0



```cisco

interface s0/1/0

description LINK\_R1

ip address 10.0.3.2 255.255.255.0

ipv6 address 2001:db8:acad:3::2/64

ipv6 address fe80::1:c link-local

no shutdown

exit

```



\### 5.4 Interface Serial 0/1/1



```cisco

interface s0/1/1

description LINK\_ISP

ip address 209.165.200.225 255.255.255.252

ipv6 address 2001:db8:feed:224::1/64

ipv6 address fe80::1:d link-local

no shutdown

exit

```



\### 5.5 Salvar configurações



```cisco

end

copy running-config startup-config

```



\## 6. Verificação da conectividade



\### 6.1 Testes entre PC3 e PC4



No terminal do PC3, executar:



```cmd

ping 10.0.5.10

ping 2001:db8:acad:5::10

```



\*\*Objetivo:\*\* verificar a comunicação entre as redes utilizando IPv4 e IPv6.



\### 6.2 Testes de conectividade com R1



No terminal do R2:



```cisco

ping 10.0.3.1

ping 2001:db8:acad:3::1

```



\*\*Objetivo:\*\* verificar a comunicação entre os roteadores.



\### 6.3 Testes de conectividade com ISP



No terminal do PC3:



```cmd

ping 209.165.200.226

ping 64.100.1.1

```



\*\*Objetivo:\*\* verificar a conectividade com a rede externa e com o endereço de teste do ISP.



Registrar os resultados efetivamente observados no Packet Tracer.



\## 7. Configuração e teste de acesso SSH



A partir do PC3, abrir o terminal e estabelecer conexão SSH com o endereço IPv4 da interface G0/0/0 do R2:



```cmd

ssh -l SSHAdmin 10.0.4.1

```



Informar a senha configurada para o usuário SSHAdmin.



Também realizar o acesso utilizando o endereço IPv6 global:



```cmd

ssh -l SSHAdmin 2001:db8:acad:4::1

```



\*\*Objetivo:\*\* validar o acesso remoto seguro ao roteador.



\## 8. Verificação das informações do roteador



Após estabelecer a conexão SSH, utilizar os comandos de consulta do Cisco IOS.



\### 8.1 Informações de hardware e software



```cisco

show version

```



Permite consultar:



\- Versão do IOS.

\- Nome da imagem do sistema operacional.

\- Memória NVRAM.

\- Memória Flash.

\- Informações do equipamento.



Filtrar informações sobre o registro de configuração:



```cisco

show version | include register

```



Permite identificar o valor do Configuration Register e interpretar o processo de inicialização do roteador.



\### 8.2 Verificar senhas configuradas



```cisco

show running-config | include password

```



Exibe as linhas da configuração em execução que contêm a palavra password.



\### 8.3 Consultar configuração inicial



```cisco

show startup-config | begin vty

```



Exibe a configuração inicial a partir da primeira ocorrência da seção VTY.



\### 8.4 Consultar tabela de roteamento IPv4



```cisco

show ip route

```



Identificar as rotas diretamente conectadas.



\*\*Código C:\*\* representa redes diretamente conectadas (Connected).



\### 8.5 Verificar interfaces IPv4



```cisco

show ip interface brief

```



Exibe um resumo das interfaces, endereços IP e estados operacionais.



Para exibir somente interfaces com endereços atribuídos:



```cisco

show ip interface brief | exclude unassigned

```



\### 8.6 Verificar interfaces IPv6



```cisco

show ipv6 interface brief

```



Permite verificar os endereços IPv6 e o estado operacional das interfaces.



O estado \*\*up/up\*\* indica que a interface e o protocolo de linha estão operacionais.



\## 9. Principais comandos utilizados



| Comando                            | Função                                              |

| ---------------------------------- | --------------------------------------------------- |

| hostname                           | Define o nome do roteador                           |

| enable secret                      | Configura senha privilegiada criptografada          |

| service password-encryption        | Criptografa senhas em texto simples na configuração |

| ip domain-name                     | Define o domínio do roteador                        |

| crypto key generate rsa            | Gera chaves criptográficas RSA                      |

| transport input ssh                | Permite conexões SSH nas linhas VTY                 |

| login local                        | Utiliza usuários cadastrados localmente             |

| ipv6 unicast-routing               | Habilita roteamento IPv6                            |

| no shutdown                        | Ativa a interface                                   |

| show version                       | Exibe informações do sistema                        |

| show ip route                      | Exibe a tabela de roteamento IPv4                   |

| show ip interface brief            | Resume o estado das interfaces IPv4                 |

| show ipv6 interface brief          | Resume o estado das interfaces IPv6                 |

| copy running-config startup-config | Salva a configuração                                |



\## 10. Checklist de conclusão



\- \[x] Configurar endereços IPv4 e IPv6 no PC3 e PC4.

\- \[x] Configurar nome e senha do roteador R2.

\- \[x] Configurar domínio e usuário SSH.

\- \[x] Gerar chaves RSA.

\- \[x] Configurar console e linhas VTY.

\- \[x] Configurar banner de segurança.

\- \[x] Habilitar roteamento IPv6.

\- \[x] Configurar as quatro interfaces do roteador.

\- \[x] Ativar todas as interfaces.

\- \[x] Salvar a configuração.

\- \[x] Testar conectividade IPv4 e IPv6.

\- \[x] Validar acesso remoto SSH.

\- \[x] Consultar informações de hardware e software.

\- \[x] Interpretar a tabela de roteamento.

\- \[x] Verificar o estado das interfaces.



\## 11. Conclusão



O laboratório revisa os principais procedimentos de configuração e administração de roteadores Cisco IOS.



Aplicados conceitos de endereçamento IPv4 e IPv6, configuração de interfaces, segurança de acesso remoto com SSH, persistência das configurações e utilização de comandos de diagnóstico.



A atividade reforça a importância de saber configurar, verificar e interpretar as informações de um roteador em uma rede corporativa.



\---



\*\*Tecnologias e conceitos:\*\* Cisco IOS | IPv4 | IPv6 | SSH | RSA | Routing | Troubleshooting | Packet Tracer



