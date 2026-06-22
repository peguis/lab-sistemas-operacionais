# Conceitos de Virtualização

## Introdução

Virtualização é uma tecnologia que permite criar versões virtuais de recursos físicos, como computadores, servidores, redes e sistemas operacionais.

Ela permite executar vários ambientes independentes utilizando o mesmo equipamento físico.

É muito utilizada em:

* Infraestrutura
* Data Centers
* Cloud Computing
* Laboratórios de testes
* Desenvolvimento

---

# O que é uma Máquina Virtual (VM)

Uma máquina virtual é um computador criado por software.

Ela possui:

* Sistema operacional próprio
* Memória RAM virtual
* Processador virtual
* Armazenamento virtual
* Rede virtual

Para o usuário, ela funciona como um computador normal.

Exemplo:

Um computador com Windows pode executar uma VM com Ubuntu.

---

# Como funciona a Virtualização

A virtualização utiliza uma camada chamada Hypervisor.

O Hypervisor controla os recursos físicos do computador e distribui para as máquinas virtuais.

Fluxo:

Hardware físico

↓

Hypervisor

↓

Máquinas virtuais

↓

Sistemas operacionais

---

# Hypervisor

O Hypervisor é o software responsável por criar e administrar máquinas virtuais.

Ele controla:

* CPU
* Memória
* Disco
* Rede

---

# Tipos de Hypervisor

## Tipo 1 — Bare Metal

Executa diretamente no hardware.

Exemplo:

Servidor físico

↓

Hypervisor

↓

Máquinas virtuais

É comum em ambientes corporativos.

Exemplos:

* VMware ESXi
* Microsoft Hyper-V Server

---

## Tipo 2 — Hosted

Executa dentro de um sistema operacional existente.

Exemplo:

Windows

↓

VirtualBox

↓

Ubuntu VM

Muito usado para:

* Estudos
* Laboratórios
* Testes

---

# Benefícios da Virtualização

## Redução de custos

Vários servidores podem rodar no mesmo equipamento físico.

---

## Facilidade de testes

Permite testar sistemas sem afetar o computador principal.

---

## Backup e recuperação

Máquinas virtuais podem ser copiadas e restauradas.

---

## Isolamento

Cada VM funciona separadamente.

Problemas em uma VM não necessariamente afetam as outras.

---

# Uso em suporte técnico

Profissionais de suporte usam virtualização para:

* Testar sistemas
* Simular ambientes
* Estudar servidores
* Criar laboratórios

Exemplo:

Criar uma VM Windows Server para estudar Active Directory.

---

# Virtualização em infraestrutura

Em empresas, é utilizada para:

* Servidores
* Aplicações internas
* Bancos de dados
* Serviços de rede

---

# Relação com Cloud Computing

Serviços de nuvem utilizam virtualização como base.

Exemplo:

Um provedor cria milhares de máquinas virtuais em servidores físicos.

---

# Relação com DevOps

A virtualização ajuda em:

* Ambientes de desenvolvimento
* Testes
* Deploys
* Automação

É uma base importante antes de estudar containers.

---

# Aprendizados

A virtualização permite criar ambientes isolados utilizando recursos físicos compartilhados. É um conhecimento essencial para suporte, infraestrutura, servidores e tecnologias modernas como cloud e DevOps.
