# Linux Lab — Laboratório Prático

## Objetivo

Este laboratório tem como objetivo praticar administração básica de um sistema Linux.

As atividades simulam tarefas realizadas por profissionais de suporte técnico e infraestrutura.

---

# Ambiente utilizado

Sistema operacional:

```text
Ubuntu Linux
```

Ferramentas:

* Terminal Linux
* Comandos do sistema
* Gerenciamento de usuários
* Gerenciamento de permissões
* Gerenciamento de serviços

---

# Laboratório 1 — Instalação do Linux em Máquina Virtual

## Objetivo

Criar um ambiente Linux isolado para estudos.

---

## Procedimento

Criar uma máquina virtual utilizando:

* VirtualBox
* ISO do Ubuntu

Configurar:

* Memória RAM
* Processador
* Disco virtual

---

## Conceito aplicado

A virtualização permite estudar sistemas sem alterar o computador principal.

---

# Laboratório 2 — Criar usuário Linux

## Objetivo

Criar uma nova conta no sistema.

---

## Comando:

```bash
sudo adduser usuario-teste
```

---

## Verificar usuário:

```bash
cat /etc/passwd
```

---

## Conceito aplicado

Usuários permitem controlar acesso ao sistema.

---

# Laboratório 3 — Alterar permissões

## Objetivo

Controlar acesso a arquivos.

---

Criar arquivo:

```bash
touch arquivo.txt
```

Ver permissões:

```bash
ls -l
```

Alterar:

```bash
chmod 755 arquivo.txt
```

---

## Conceito aplicado

Permissões Linux utilizam:

* r = leitura
* w = escrita
* x = execução

---

# Laboratório 4 — Usar sudo

## Objetivo

Executar tarefas administrativas.

---

Exemplo:

```bash
sudo apt update
```

---

## Conceito aplicado

O sudo permite executar comandos com privilégios administrativos sem utilizar o usuário root diretamente.

---

# Laboratório 5 — Gerenciar processos

## Objetivo

Analisar programas em execução.

---

Comando:

```bash
ps aux
```

Monitoramento:

```bash
top
```

---

## Analisar:

* CPU
* Memória
* Processos ativos

---

# Laboratório 6 — Gerenciar serviços

## Objetivo

Controlar serviços Linux.

---

Ver status:

```bash
systemctl status ssh
```

Iniciar:

```bash
sudo systemctl start ssh
```

Parar:

```bash
sudo systemctl stop ssh
```

---

# Laboratório 7 — Diagnóstico de rede

## Objetivo

Testar conectividade.

---

Ver IP:

```bash
ip addr
```

Testar conexão:

```bash
ping google.com
```

Consultar DNS:

```bash
nslookup google.com
```

---

# Laboratório 8 — Atualização do sistema

## Objetivo

Manter o sistema atualizado.

---

Comandos:

```bash
sudo apt update
```

```bash
sudo apt upgrade
```

---

# Evidências futuras

Adicionar prints em:

```text
evidencias/linux/
```

Sugestões:

* Ubuntu instalado
* Terminal aberto
* Usuário criado
* Permissões alteradas
* Processos
* Serviços

---

# Problemas simulados

## Caso 1 — Usuário sem permissão

Investigar:

* Dono do arquivo
* Grupo
* chmod

---

## Caso 2 — Serviço parado

Investigar:

* Status
* Logs
* Reinício do serviço

---

## Caso 3 — Máquina sem rede

Investigar:

* IP
* Gateway
* DNS

---

# Aprendizados

Neste laboratório foram praticados conceitos de Linux voltados para suporte técnico e infraestrutura, incluindo usuários, permissões, processos, serviços e diagnóstico.
