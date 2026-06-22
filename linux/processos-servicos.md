# Processos e Serviços no Linux

## Introdução

No Linux, processos e serviços são responsáveis pela execução de programas e funcionalidades do sistema.

Para profissionais de suporte e infraestrutura, entender esses conceitos ajuda no monitoramento, diagnóstico e manutenção de servidores.

---

# O que são processos?

Um processo é um programa que está sendo executado no sistema.

Cada processo possui:

* Identificador (PID)
* Usuário responsável
* Uso de CPU
* Uso de memória
* Estado de execução

Exemplos:

* Navegador aberto
* Servidor web
* Aplicação rodando em segundo plano

---

# PID (Process Identifier)

Todo processo recebe um número único chamado PID.

Exemplo:

```text
PID 2450
```

Esse número permite identificar e controlar processos.

---

# Visualizando processos

## Comando ps

O comando `ps` mostra processos em execução.

Exemplo:

```bash
ps
```

Mostra:

* Processos do usuário atual
* PID
* Status

---

## ps aux

Exibe todos os processos do sistema.

```bash
ps aux
```

Mostra:

* Usuário
* PID
* CPU utilizada
* Memória
* Comando executado

---

# Monitoramento em tempo real

## top

O comando `top` mostra processos em tempo real.

```bash
top
```

Permite analisar:

* CPU
* Memória
* Processos ativos

---

## htop

Uma versão mais visual do top.

```bash
htop
```

Facilita:

* Navegação
* Identificação de processos pesados

---

# Finalizando processos

Quando um programa trava, podemos encerrar o processo.

Comando:

```bash
kill PID
```

Exemplo:

```bash
kill 2450
```

---

# Encerramento forçado

Quando o processo não responde:

```bash
kill -9 PID
```

Força o encerramento.

---

# O que são serviços?

Serviços são programas executados em segundo plano.

Eles iniciam automaticamente e fornecem funções para o sistema.

Exemplos:

* Servidor web
* Banco de dados
* Serviço de rede
* SSH

---

# Systemd

A maioria das distribuições Linux modernas utiliza o systemd para gerenciar serviços.

O principal comando é:

```bash
systemctl
```

---

# Ver status de serviço

Exemplo:

```bash
systemctl status ssh
```

Mostra:

* Se está ativo
* Erros
* Logs recentes

---

# Iniciar serviço

```bash
sudo systemctl start nome-servico
```

Exemplo:

```bash
sudo systemctl start ssh
```

---

# Parar serviço

```bash
sudo systemctl stop nome-servico
```

---

# Reiniciar serviço

Usado quando um serviço apresenta falha:

```bash
sudo systemctl restart nome-servico
```

---

# Habilitar serviço na inicialização

Faz o serviço iniciar junto com o sistema.

```bash
sudo systemctl enable nome-servico
```

---

# Exemplos de serviços importantes

## SSH

Permite acesso remoto ao Linux.

Uso:

* Administração de servidores
* Suporte remoto

---

## Firewall

Controla conexões de rede.

Exemplo:

* Bloquear portas
* Permitir serviços

---

## Cron

Executa tarefas automaticamente.

Exemplo:

* Backups
* Rotinas agendadas

---

# Logs do sistema

Logs registram eventos do sistema.

São usados para investigação.

Local comum:

```text
/var/log
```

Exemplos:

* Erros
* Tentativas de acesso
* Falhas de serviço

---

# Troubleshooting de serviços

Quando um serviço não funciona:

1. Verificar status

```bash
systemctl status serviço
```

2. Verificar logs

3. Reiniciar serviço

4. Testar novamente

---

# Situações comuns no suporte

## Servidor indisponível

Verificar:

* Serviço ativo
* Rede
* Logs

## Aplicação parada

Verificar:

* Processo
* Serviço relacionado

## Lentidão

Analisar:

* CPU
* Memória
* Processos

---

# Aprendizados

Neste estudo foram abordados processos, serviços, monitoramento e gerenciamento de aplicações no Linux, conhecimentos importantes para administração de sistemas e infraestrutura.
