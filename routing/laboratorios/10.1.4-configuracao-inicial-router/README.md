\# 10.1.4 – Configuração Inicial do Roteador Cisco



\## Objetivo



Realizar a configuração inicial de um roteador Cisco utilizando a CLI (Command Line Interface) no Cisco Packet Tracer.



O laboratório aborda configurações básicas de segurança, identificação do equipamento, acesso administrativo e persistência das configurações.



\## Tecnologias e ferramentas



\- Cisco Packet Tracer

\- Cisco IOS

\- CLI (Command Line Interface)

\- Roteador Cisco

\- Conexão via porta Console



\## 1. Verificação da configuração padrão



Estabelecer uma conexão entre o computador e o roteador R1 utilizando o cabo Console.



Acessar o modo EXEC privilegiado:



```cisco

Router> enable

Router#

```



Consultar a configuração atual:



```cisco

Router# show running-config

```



Verificar a configuração de inicialização na NVRAM:



```cisco

Router# show startup-config

```



\*\*Observação:\*\* Caso apareça a mensagem `startup-config is not present`, significa que ainda não existe uma configuração de inicialização salva na NVRAM.



\## 2. Configuração inicial do roteador



Entrar no modo de configuração global:



```cisco

Router# configure terminal

```



\### 2.1. Configurar hostname



Alterar o nome padrão do roteador:



```cisco

Router(config)# hostname R1

```



\### 2.2. Configurar banner MOTD



Criar uma mensagem de advertência para usuários que tentarem acessar o equipamento:



```cisco

R1(config)# banner motd #Unauthorized access is strictly prohibited.#

```



\### 2.3. Configurar senhas



Definir senha para acesso ao modo EXEC privilegiado:



```cisco

R1(config)# enable password cisco

```



Configurar senha privilegiada criptografada:



```cisco

R1(config)# enable secret itsasecret

```



Configurar senha para acesso via console:



```cisco

R1(config)# line console 0

R1(config-line)# password letmein

R1(config-line)# login

R1(config-line)# exit

```



\### 2.4. Criptografar senhas em texto simples



Habilitar a criptografia das senhas em texto simples na configuração:



```cisco

R1(config)# service password-encryption

```



\### 2.5. Sair do modo de configuração



```cisco

R1(config)# end

```



\## 3. Verificação das configurações



Consultar a configuração em execução:



```cisco

R1# show running-config

```



Verificar:

\- Hostname configurado como R1.

\- Banner MOTD presente.

\- Senha de console configurada.

\- Senhas protegidas na configuração.

\- Senha enable secret configurada.



\## 4. Teste de autenticação



Encerrar a sessão atual do console e pressionar ENTER para iniciar uma nova sessão.



O roteador deverá apresentar o banner MOTD e solicitar autenticação.



Após informar a senha do console, acessar o modo EXEC privilegiado:



```cisco

R1> enable

R1#

```



Informar a senha privilegiada correspondente.



\*\*Importante:\*\* Quando `enable secret` e `enable password` estão configurados simultaneamente, o IOS utiliza `enable secret` para autenticação no modo EXEC privilegiado.



\## 5. Salvar a configuração na NVRAM



Salvar a configuração atual para que ela seja preservada após uma reinicialização:



```cisco

R1# copy running-config startup-config

```



Forma abreviada:



```cisco

R1# copy run start

```



Verificar a configuração salva:



```cisco

R1# show startup-config

```



\## 6. Backup opcional na memória Flash



Consultar os arquivos armazenados na memória Flash:



```cisco

R1# show flash

```



Copiar a configuração de inicialização para a memória Flash:



```cisco

R1# copy startup-config flash

```



Verificar se o arquivo foi armazenado:



```cisco

R1# show flash

```



\## Principais comandos utilizados



| Comando | Finalidade |

|---|---|

| `enable` | Acessar modo privilegiado |

| `configure terminal` | Entrar no modo de configuração global |

| `hostname R1` | Configurar nome do roteador |

| `banner motd` | Configurar mensagem de advertência |

| `enable password` | Configurar senha privilegiada |

| `enable secret` | Configurar senha privilegiada protegida |

| `line console 0` | Configurar acesso via console |

| `login` | Exigir autenticação na linha |

| `service password-encryption` | Ofuscar senhas em texto simples |

| `show running-config` | Exibir configuração atual |

| `show startup-config` | Exibir configuração de inicialização |

| `copy run start` | Salvar configuração na NVRAM |

| `show flash` | Exibir conteúdo da memória Flash |



\## Conceitos aprendidos



\- Diferença entre os modos EXEC usuário e privilegiado.

\- Acesso administrativo por console.

\- Configuração de hostname.

\- Configuração de banner MOTD.

\- Autenticação por senha.

\- Diferença entre `enable password` e `enable secret`.

\- Proteção de senhas na configuração.

\- Diferença entre RAM, NVRAM e memória Flash.

\- Diferença entre `running-config` e `startup-config`.

\- Persistência das configurações após reinicialização.



\## Conclusão



O laboratório permitiu praticar a configuração inicial de um roteador Cisco, aplicando controles básicos de acesso e segurança.



Também foi possível compreender a importância de salvar as configurações na NVRAM para evitar a perda das alterações após uma reinicialização do equipamento.



\---



\*\*Curso:\*\* Cisco Networking Academy – CCNA



\*\*Atividade:\*\* 10.1.4 – Packet Tracer: Configure Initial Router Settings



\*\*Categoria:\*\* Routing



\*\*Ferramenta:\*\* Cisco Packet Tracer



\*\*Status:\*\* Laboratório de estudos

