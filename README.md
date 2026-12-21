# Laboratório de logs centralizados com rsyslog

Envio de logs de um cliente para um servidor central via TCP.

## Ambiente
- VirtualBox, rede em modo Bridge
- Cliente: Ubuntu Server 24.04
- Servidor: Ubuntu Server 26.04

`Cliente → TCP 514 → Servidor`

## Configuração
Servidor (`/etc/rsyslog.conf`):
```
module(load="imtcp")
input(type="imtcp" port="514")
```
Cliente (`/etc/rsyslog.d/50-default.conf`):
```
*.* @@192.168.15.139:514
```
Depois, em cada máquina: `sudo systemctl restart rsyslog`

## Testes
![Configuração do cliente](1-cliente-config.png)
![Porta aberta no servidor](2-servidor-porta.png)
![Envio pelo cliente](3-cliente-envio.png)
![Log recebido no servidor](4-servidor-log.png)

## Problema encontrado
A conexão estava ativa, mas o log não era gravado. Com o `tcpdump`,
vi o erro `No space left on device` e uma regra de envio antiga no
servidor. Removi a regra e limpei os logs.

## Próximos passos
- Criptografar o envio com TLS
- Separar os logs por máquina
- Integrar com um SIEM
