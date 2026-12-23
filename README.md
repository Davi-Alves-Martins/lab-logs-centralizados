# Laboratório de logs centralizados com rsyslog
 
Laboratório em que um **cliente** envia seus logs por TCP para um **servidor central**, usando rsyslog em duas VMs Ubuntu Server. Depois da primeira versão, acrescentei uma **fila em disco** no cliente, para não perder logs quando o servidor estiver fora do ar.
 
## Objetivo
 
- Centralizar logs de uma máquina em outra.
- Entender o caminho de uma mensagem de log, do `logger` até o arquivo no servidor.
- Investigar e documentar problemas reais que apareceram no caminho.
 
## Ambiente
 
| Máquina | Sistema | Função |
|---|---|---|
| `uvunt-client-log` | Ubuntu Server 24.04 | Cliente (envia os logs) |
| `ubunt-server-log` | Ubuntu Server 26.04 | Servidor (recebe e grava) |
 
- Virtualização: VirtualBox
- Rede: modo Bridge, as duas VMs na mesma rede local
- Porta: TCP 514
 
## Arquitetura
 
```
Cliente (rsyslog)  --TCP 514-->  Servidor (rsyslog)  -->  /var/log/syslog
```
 
## Configuração base
 
**Servidor**, em `/etc/rsyslog.conf` (descomentar as duas linhas):
 
```
module(load="imtcp")
input(type="imtcp" port="514")
module(loads="imudp")
input(type="imudp" port="514)
```
 
**Cliente**, no fim de `/etc/rsyslog.d/50-default.conf`:
 
```
*.* @@IP_DO_SERVIDOR:514
```
 
O `@@` indica envio por TCP (um único `@` seria UDP). Em cada máquina:
 
```bash
sudo rsyslogd -N1                  # valida a sintaxe
sudo systemctl restart rsyslog
```
 
## Teste inicial
 
Configuração do cliente:
 
![Configuração do cliente](client-config.png)
 
Configuração do servidor:
 
![Configuração do servidor](server-config.png)
 
Envio de uma mensagem pelo cliente e recebida pelo servidor:
  
![Log recebido no servidor](result.png)
 
## Problema encontrado: disco cheio no servidor
 
A conexão estava ativa (`ESTAB`), mas as mensagens não eram gravadas. Com o `tcpdump -i enp0s3 -A port 514` vi o erro `No space left on device`: o disco do servidor estava cheio.
 
Também apareceu no servidor uma regra de envio antiga, apontando para `10.0.2.15`, o endereço da época em que a VM usava NAT. Minha hipótese é que essa regra gerava logs em excesso.
 
**Solução:** parei o rsyslog, removi a regra de envio do servidor (que só deve receber), limpei os logs e reiniciei o serviço.
 
## Melhoria: fila em disco no cliente
 
Após publicar o projeto, profissionais da área comentaram duas sugestões: usar fila em disco no cliente e configurar o logrotate no servidor. Esta seção documenta a primeira.
 
### Por que
 
Com a regra simples `@@`, se o servidor cai, o cliente não tem para onde enviar e as mensagens se perdem. Com uma **fila**, elas ficam guardadas e são entregues quando o servidor volta.
 
```
logger -> rsyslog (cliente) -> [FILA] -> TCP -> servidor
```
 
### Antes: sem fila
 
Com o servidor parado, enviei três mensagens do cliente. Em seguida religuei o servidor e procurei por elas no log:
 
```bash
grep "teste antes" /var/log/syslog
```
 
![Teste antes da fila](antes-sem-fila.png)
 
### Configuração
 
Comentei a regra antiga e adicionei a nova `action` no `50-default.conf` do cliente:
 
```
#*.* @@192.168.15.139:514
*.* action(type="omfwd"
    target="192.168.15.139"
    port="514"
    protocol="tcp"
    action.resumeRetryCount="-1"
    queue.type="LinkedList"
    queue.filename="fila_envio"
    queue.maxdiskspace="1g"
    queue.saveonshutdown="on")
```
 
![Nova configuração do cliente](nova-config-cliente.png)
 
| Parâmetro | O que faz |
|---|---|
| `type="omfwd"` | Módulo que encaminha logs pela rede (o `@@` era um atalho dele) |
| `target`, `port`, `protocol` | Destino e protocolo do envio |
| `action.resumeRetryCount="-1"` | Tenta reconectar indefinidamente, sem desistir |
| `queue.type="LinkedList"` | Fila em memória que cresce conforme a necessidade |
| `queue.filename` | Nome-base dos arquivos de fila; com ele, a fila pode usar o disco |
| `queue.maxdiskspace="1g"` | Limite de 1 GB em disco, para a fila não encher a partição |
| `queue.saveonshutdown="on"` | Grava a fila em disco quando o rsyslog é parado |
 
### Teste
 
1. **Servidor:** parei o rsyslog (`systemctl stop syslog.socket rsyslog`).
2. **Cliente:** enviei `fila-1`, `fila-2` e `fila-3` com `logger`.
3. **Cliente:** parei o rsyslog, o que gravou a fila em disco.
4. **Cliente:** conferi `/var/spool/rsyslog/`.
 
![Fila em disco no cliente](fila-funcionando.png)
 
Os arquivos `fila_envio.00000001` (mensagens) e `fila_envio.qi` (índice da fila) apareceram no spool.
 
5. **Servidor e cliente:** religuei o rsyslog nas duas máquinas.
6. **Servidor:** procurei as mensagens com `grep "fila-" /var/log/syslog`.
 
### Resultado
 
As três mensagens, geradas enquanto o servidor estava fora do ar, chegaram ao `/var/log/syslog` do servidor:
 
![Mensagens recebidas no servidor](chegando-mensagens.png)
 
### Observações
 
- O aviso `Stopping 'rsyslog.service', but its triggering units are still active: syslog.socket` é esperado. O `syslog.socket` é a unidade que pode reativar o rsyslog sozinho, por isso nos testes parei os dois.
- Os arquivos da fila **permanecem** em `/var/spool/rsyslog/` depois da entrega. O que indica uma fila saudável é o tamanho se estabilizar, e não crescer.
- Com o servidor fora, as mensagens de erro do próprio rsyslog do cliente (`cannot connect`) também entram na fila, porque a regra `*.*` envia todos os logs. Elas chegam ao servidor junto com as demais.
 
## Limitações
 
- **TCP sem confirmação por mensagem:** uma mensagem enviada no instante exato da queda pode se perder, porque o rsyslog considera enviado o que entregou ao TCP. Não observei isso neste teste, mas é um risco conhecido. Uma alternativa é o protocolo **RELP**, em que o servidor confirma cada mensagem.
- **Logrotate e partição separada ainda não implementados:** são as outras sugestões recebidas e ficam como próximos passos.
- **Sem criptografia:** o envio na porta 514 trafega em texto puro.
 
 
## O que aprendi
 
- O caminho de uma mensagem de log e a diferença entre inputs, regras e actions no rsyslog.
- A diferença entre UDP (`@`) e TCP (`@@`) e o que muda na confiabilidade.
- Como usar `ss`, `tcpdump`, `journalctl` e `grep` para descobrir em qual ponto do caminho a mensagem parava.
- Como funcionam filas no rsyslog e por que limitar o espaço em disco delas.

## Próximos passos
 
- [ ] Configurar o `logrotate` no servidor com limite por tamanho
- [ ] Colocar `/var/log` em uma partição separada
- [ ] Testar o RELP no lugar do TCP simples
- [ ] Criptografar o envio com TLS
- [ ] Separar os logs por máquina no servidor
- [ ] Integrar os logs a um SIEM

