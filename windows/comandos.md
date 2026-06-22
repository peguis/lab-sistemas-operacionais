# Comandos Windows

## Introdução

Os comandos do Windows são ferramentas utilizadas para diagnóstico, configuração e manutenção do sistema.

No suporte técnico, comandos ajudam a identificar problemas de rede, desempenho, arquivos corrompidos e informações do computador.

---

# ipconfig

Comando utilizado para visualizar informações de rede.

Exemplo:

```cmd
ipconfig
```

Mostra:

* Endereço IPv4
* Máscara de rede
* Gateway padrão

---

## ipconfig /all

Exibe informações completas da configuração de rede.

```cmd
ipconfig /all
```

Mostra:

* Adaptadores de rede
* DNS
* DHCP
* Endereço MAC

Uso no suporte:

Identificar problemas de conexão e configuração de rede.

---

## ipconfig /renew

Renova o endereço IP do computador.

```cmd
ipconfig /renew
```

Uso:

Resolver problemas quando o computador não recebe IP corretamente.

---

# ping

Comando utilizado para testar conectividade.

Exemplo:

```cmd
ping google.com
```

Verifica:

* Comunicação com outro dispositivo
* Tempo de resposta
* Perda de pacotes

Uso no suporte:

Testar se existe comunicação de rede.

---

# tracert

Mostra o caminho que os dados percorrem até um destino.

Exemplo:

```cmd
tracert google.com
```

Ajuda a identificar:

* Onde ocorre falha de conexão
* Problemas de rota

---

# nslookup

Comando usado para consultar DNS.

Exemplo:

```cmd
nslookup google.com
```

Mostra:

* Servidor DNS utilizado
* Endereço IP relacionado ao domínio

Uso:

Diagnóstico de problemas de resolução de nomes.

---

# hostname

Mostra o nome do computador.

```cmd
hostname
```

Uso:

Identificação do equipamento em uma rede.

---

# systeminfo

Exibe informações detalhadas do sistema.

```cmd
systeminfo
```

Mostra:

* Versão do Windows
* Memória
* Processador
* Atualizações instaladas

---

# tasklist

Lista processos em execução.

```cmd
tasklist
```

Uso:

Verificar programas ativos no computador.

---

# taskkill

Finaliza um processo.

Exemplo:

```cmd
taskkill /IM programa.exe
```

Uso:

Encerrar aplicativos travados.

---

# netstat

Exibe conexões de rede ativas.

```cmd
netstat
```

Mostra:

* Conexões abertas
* Portas utilizadas
* Comunicação de rede

Uso:

Análise básica de rede.

---

# sfc

Ferramenta para verificar arquivos do sistema.

Comando:

```cmd
sfc /scannow
```

Realiza:

* Verificação de arquivos corrompidos
* Correção automática quando possível

Uso:

Resolver problemas do Windows.

---

# chkdsk

Verifica o disco rígido.

```cmd
chkdsk
```

Analisa:

* Erros no disco
* Problemas no sistema de arquivos

---

# shutdown

Comando para desligar ou reiniciar o computador.

Desligar:

```cmd
shutdown /s
```

Reiniciar:

```cmd
shutdown /r
```

---

# Ferramentas abertas por comando

## Gerenciador de Tarefas

```cmd
taskmgr
```

## Serviços

```cmd
services.msc
```

## Visualizador de Eventos

```cmd
eventvwr
```

## Informações do sistema

```cmd
msinfo32
```

---

# Exemplos de uso em suporte técnico

## Usuário sem internet

Comandos:

```cmd
ipconfig
ping gateway
ping google.com
nslookup google.com
```

---

## Computador lento

Verificar:

```cmd
tasklist
```

E analisar processos pelo Gerenciador de Tarefas.

---

## Sistema apresentando erros

Executar:

```cmd
sfc /scannow
```

---

# Aprendizados

Os comandos Windows são ferramentas essenciais para analistas de suporte técnico, permitindo diagnosticar problemas de rede, sistema operacional e desempenho de computadores.
