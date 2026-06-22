# Docker e Containers

## Introdução

Containers são uma tecnologia utilizada para executar aplicações de forma isolada.

Eles permitem empacotar uma aplicação junto com suas dependências, garantindo que ela funcione da mesma forma em diferentes ambientes.

Docker é uma das principais ferramentas utilizadas para criação e gerenciamento de containers.

---

# O que é um Container?

Um container é um ambiente isolado que executa uma aplicação.

Ele compartilha o kernel do sistema operacional, mas mantém seus próprios:

* Arquivos
* Processos
* Bibliotecas
* Configurações

Exemplo:

Um computador pode executar:

```text
Sistema Operacional

├── Container Web
├── Container Banco de Dados
└── Container API
```

Cada container funciona separado.

---

# O que é Docker?

Docker é uma plataforma utilizada para criar, executar e gerenciar containers.

Ele facilita:

* Desenvolvimento
* Testes
* Deploy
* Administração de aplicações

---

# Como funciona o Docker

O Docker possui alguns componentes principais:

## Docker Engine

É o serviço responsável por executar containers.

Ele controla:

* Criação
* Inicialização
* Parada
* Remoção

---

# Imagem Docker

Uma imagem é um modelo pronto utilizado para criar containers.

Ela contém:

* Sistema base
* Aplicação
* Dependências
* Configurações

Exemplo:

Imagem:

```text
Ubuntu + Apache
```

A partir dela podemos criar um container.

---

# Container Docker

O container é a execução de uma imagem.

Fluxo:

Imagem

↓

Criar

↓

Container rodando

Exemplo:

Imagem:

```text
nginx
```

↓

Container:

```text
Servidor web ativo
```

---

# Dockerfile

O Dockerfile é um arquivo usado para criar imagens personalizadas.

Ele define:

* Sistema base
* Instalações
* Configurações
* Comandos

Exemplo:

```dockerfile
FROM ubuntu

RUN apt update

CMD bash
```

---

# Principais comandos Docker

## Ver versão

```bash
docker --version
```

---

## Ver containers ativos

```bash
docker ps
```

---

## Ver todos os containers

```bash
docker ps -a
```

---

## Baixar uma imagem

Exemplo:

```bash
docker pull nginx
```

---

## Criar um container

Exemplo:

```bash
docker run nginx
```

---

## Parar um container

```bash
docker stop nome
```

---

## Remover container

```bash
docker rm nome
```

---

## Listar imagens

```bash
docker images
```

---

# Diferença entre VM e Container

## Máquina Virtual

Possui:

* Sistema operacional completo
* Kernel próprio
* Maior consumo de recursos

Exemplo:

```text
Windows

├── VM Ubuntu
│   └── Aplicação
```

---

## Container

Possui:

* Aplicação
* Bibliotecas necessárias
* Compartilha kernel

Exemplo:

```text
Linux

├── Container App
├── Container Banco
└── Container Web
```

---

# Comparação

| VM                  | Container            |
| ------------------- | -------------------- |
| Sistema completo    | Aplicação isolada    |
| Mais pesado         | Mais leve            |
| Inicialização lenta | Inicialização rápida |
| Usa mais recursos   | Usa menos recursos   |
| Virtualiza hardware | Virtualiza ambiente  |

---

# Docker em infraestrutura

Docker é utilizado para:

* Hospedar aplicações
* Criar ambientes de teste
* Automatizar deploys
* Padronizar sistemas

---

# Docker e DevOps

Docker é uma tecnologia importante para DevOps.

Ele ajuda em:

* Integração contínua
* Entrega contínua
* Automação
* Escalabilidade

Ferramentas relacionadas:

* CI/CD
* Kubernetes
* Cloud

---

# Uso em suporte técnico

Conhecimento básico de Docker ajuda em:

* Identificar containers parados
* Verificar logs
* Reiniciar serviços
* Apoiar equipes de desenvolvimento

---

# Exemplos de uso

Aplicação web:

Container 1:

```text
Nginx
```

Container 2:

```text
API
```

Container 3:

```text
Banco de dados
```

Todos funcionando juntos.

---

# Aprendizados

Containers e Docker são tecnologias fundamentais para ambientes modernos de desenvolvimento e infraestrutura, permitindo criar aplicações isoladas, portáveis e fáceis de gerenciar.
