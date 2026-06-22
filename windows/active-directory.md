# Active Directory (AD)

## Introdução

O Active Directory (AD) é um serviço da Microsoft utilizado para gerenciar usuários, computadores, recursos e permissões dentro de uma rede corporativa.

Ele permite que uma empresa tenha controle centralizado sobre seus dispositivos e usuários.

É muito utilizado em ambientes de infraestrutura e suporte técnico.

---

# O que é um Domínio?

Um domínio é uma estrutura que permite administrar vários computadores e usuários de forma centralizada.

Exemplo:

Uma empresa possui:

* 200 computadores
* 200 usuários
* Sistemas internos
* Pastas compartilhadas

Com um domínio, o administrador consegue controlar tudo através de um servidor.

---

# Controlador de Domínio (Domain Controller)

O Domain Controller (DC) é o servidor responsável pelo Active Directory.

Ele realiza tarefas como:

* Autenticação de usuários
* Armazenamento de informações do domínio
* Aplicação de políticas
* Controle de acesso

Quando um usuário entra no computador da empresa, o DC valida suas credenciais.

---

# Usuários no Active Directory

O AD permite criar e gerenciar usuários.

Exemplos:

Usuário:

```text
pedro.guilherme
```

Informações armazenadas:

* Nome
* Login
* Senha
* Grupo
* Permissões

---

# Grupos

Grupos facilitam o gerenciamento de permissões.

Em vez de configurar usuário por usuário, o administrador adiciona usuários a grupos.

Exemplos:

## Grupo TI

Permissões:

* Administração de computadores
* Acesso a ferramentas

## Grupo Financeiro

Permissões:

* Acesso a arquivos financeiros

---

# Unidades Organizacionais (OU)

As Organizational Units (OU) são usadas para organizar objetos dentro do domínio.

Exemplo:

```text
Empresa

├── TI

├── RH

├── Financeiro

└── Usuários
```

Cada OU pode receber regras específicas.

---

# Políticas de Grupo (GPO)

As Group Policy Objects (GPO) permitem aplicar configurações automaticamente.

Exemplos:

* Bloquear painel de controle
* Configurar senha mínima
* Instalar configurações
* Restringir usuários
* Aplicar regras de segurança

---

# Autenticação

Quando um usuário entra em um computador corporativo:

1. Usuário informa login e senha

2. Computador envia solicitação ao domínio

3. Controlador de domínio valida

4. Usuário recebe acesso conforme permissões

---

# Active Directory e Segurança

O AD ajuda a aplicar boas práticas:

* Controle de acesso
* Permissões organizadas
* Políticas de senha
* Auditoria de usuários

---

# Situações comuns no suporte técnico

Problemas relacionados ao Active Directory:

## Usuário não consegue entrar

Verificar:

* Usuário bloqueado
* Senha expirada
* Problema de comunicação com domínio

---

## Usuário sem acesso a pasta

Verificar:

* Grupo do usuário
* Permissão da pasta
* Política aplicada

---

## Computador fora do domínio

Verificar:

* Conexão com rede corporativa
* Comunicação com servidor
* Associação ao domínio

---

# Ferramentas utilizadas

## Usuários e Computadores do Active Directory

Ferramenta:

```text
dsa.msc
```

Utilizada para:

* Criar usuários
* Criar grupos
* Alterar permissões

## Gerenciamento de Políticas

Ferramenta:

```text
gpmc.msc
```

Utilizada para:

* Criar
* Editar
* Aplicar GPOs

---

# Relação com suporte e infraestrutura

O conhecimento de Active Directory é importante para profissionais que atuam com:

* Service Desk
* Suporte Técnico
* Infraestrutura Júnior

Atividades comuns:

* Criar usuários
* Desbloquear contas
* Alterar permissões
* Resolver problemas de login

---

# Aprendizados

O Active Directory é uma ferramenta fundamental em ambientes corporativos Windows, permitindo gerenciamento centralizado de usuários, computadores, permissões e políticas de segurança.
