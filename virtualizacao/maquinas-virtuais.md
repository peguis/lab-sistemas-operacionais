# Máquinas Virtuais

## Introdução

Uma Máquina Virtual (VM) é um ambiente criado por software que simula um computador físico.

Ela permite instalar e executar sistemas operacionais completos dentro de outro sistema.

Exemplo:

Computador principal:

```text
Windows 11
```

Máquina Virtual:

```text
Ubuntu Linux
```

Os dois funcionam ao mesmo tempo.

---

# Estrutura de uma Máquina Virtual

Uma VM possui recursos virtuais:

## Processador (CPU)

A máquina virtual recebe uma quantidade de processamento do computador físico.

Exemplo:

Computador:

```text
Intel i5 - 4 núcleos
```

VM:

```text
2 núcleos virtuais
```

---

## Memória RAM

A RAM é compartilhada entre o sistema principal e a VM.

Exemplo:

Computador:

```text
16 GB RAM
```

VM:

```text
4 GB RAM
```

---

## Armazenamento

A VM utiliza um disco virtual.

Exemplo:

Arquivo:

```text
ubuntu.vdi
```

Esse arquivo representa o disco da máquina virtual.

---

## Rede

A VM pode utilizar diferentes modos de rede.

Principais:

* NAT
* Bridge
* Host-only

---

# VirtualBox

O VirtualBox é um software de virtualização utilizado para criar e gerenciar máquinas virtuais.

Ele é muito usado em:

* Estudos
* Laboratórios
* Testes
* Desenvolvimento

---

# Criando uma VM

Processo básico:

1. Instalar VirtualBox

2. Criar nova máquina virtual

3. Escolher sistema operacional

Exemplo:

```text
Ubuntu Linux
```

4. Definir recursos:

* RAM
* CPU
* Disco

5. Instalar o sistema operacional

---

# Configuração recomendada para laboratório

Exemplo:

## Ubuntu Desktop

Memória:

```text
4 GB RAM
```

Processadores:

```text
2 CPUs
```

Disco:

```text
25 GB
```

---

# Modos de rede

## NAT

A VM usa a internet através do computador principal.

Exemplo:

```text
VM
 |
Windows
 |
Internet
```

Vantagem:

Fácil configuração.

Uso:

Estudos e testes.

---

## Bridge

A VM aparece como outro dispositivo na rede.

Exemplo:

```text
Roteador

├── PC
└── VM
```

Uso:

Simular máquinas reais na rede.

---

## Host-only

A VM comunica apenas com o computador principal.

Uso:

Laboratórios isolados.

---

# Snapshots

Snapshots são pontos de restauração da VM.

Exemplo:

Antes de testar uma configuração:

Criar snapshot

↓

Fazer alterações

↓

Se der problema:

Voltar snapshot

---

# Clonagem de máquinas virtuais

É possível copiar uma VM existente.

Uso:

Criar vários ambientes iguais.

Exemplo:

Servidor 1

↓

Clonar

↓

Servidor 2

---

# Uso em suporte técnico

Máquinas virtuais permitem:

* Testar programas
* Simular problemas
* Aprender sistemas
* Criar ambientes seguros

Exemplo:

Testar uma instalação sem afetar o computador principal.

---

# Uso em infraestrutura

Em empresas, VMs são usadas para:

* Servidores web
* Servidores de arquivos
* Banco de dados
* Serviços internos

---

# Exemplo de laboratório

Ambiente:

Computador físico:

```text
Windows
```

VM 1:

```text
Ubuntu Server
```

VM 2:

```text
Windows Server
```

Objetivo:

Simular uma pequena infraestrutura.

---

# Boas práticas

Ao criar VMs:

* Não deixar pouca memória
* Usar snapshots
* Organizar nomes
* Manter backups
* Documentar configurações

---

# Aprendizados

Máquinas virtuais são uma ferramenta essencial para criar laboratórios, estudar infraestrutura e testar tecnologias sem modificar o ambiente principal.
