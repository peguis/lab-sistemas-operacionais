# Windows Lab — Laboratório Prático

## Objetivo

Este laboratório tem como objetivo praticar tarefas básicas de administração e suporte técnico em um ambiente Windows.

As atividades simulam situações encontradas no dia a dia de um analista de Service Desk e Infraestrutura.

---

# Ambiente utilizado

Sistema operacional:

```text
Windows
```

Ferramentas utilizadas:

* Configurações do Windows
* Prompt de Comando (CMD)
* Gerenciador de Tarefas
* Gerenciamento de Usuários
* Gerenciamento de Serviços

---

# Laboratório 1 — Criar usuário

## Objetivo

Criar um novo usuário no Windows.

---

## Procedimento

Acessar:

```text
Configurações
↓
Contas
↓
Outros usuários
↓
Adicionar conta
```

Criar usuário de teste.

---

## Conceito aplicado

Usuários permitem controlar acesso ao computador.

Tipos:

* Administrador
* Usuário padrão

---

# Laboratório 2 — Verificar tipo de usuário

## Objetivo

Identificar permissões da conta.

---

## Procedimento

Acessar:

```text
Configurações
↓
Contas
↓
Informações
```

Verificar:

* Tipo da conta
* Permissões

---

## Conceito aplicado

O princípio do menor privilégio recomenda que usuários tenham somente os acessos necessários.

---

# Laboratório 3 — Alterar permissões de pasta

## Objetivo

Controlar acesso a arquivos.

---

## Procedimento

Criar uma pasta:

```text
Laboratorio-TI
```

Abrir:

```text
Propriedades
↓
Segurança
↓
Editar permissões
```

Alterar:

* Leitura
* Escrita
* Controle total

---

## Conceito aplicado

Permissões protegem informações contra acessos indevidos.

---

# Laboratório 4 — Gerenciar processos

## Objetivo

Analisar programas em execução.

---

## Ferramenta:

Gerenciador de Tarefas

Abrir:

```text
Ctrl + Shift + Esc
```

Verificar:

* CPU
* Memória
* Disco
* Rede

---

## Situação simulada

Computador lento.

Investigação:

* Processo consumindo muita CPU
* Programa travado
* Alto uso de memória

---

# Laboratório 5 — Gerenciar serviços

## Objetivo

Verificar serviços do Windows.

---

Abrir:

```text
services.msc
```

Analisar:

* Serviços ativos
* Tipo de inicialização
* Status

---

## Exemplos de serviços

* Windows Update
* Firewall
* Spooler de impressão

---

# Laboratório 6 — Diagnóstico de rede

## Objetivo

Testar conexão.

---

## Comandos utilizados

Ver configuração:

```cmd
ipconfig
```

Testar comunicação:

```cmd
ping google.com
```

Consultar DNS:

```cmd
nslookup google.com
```

---

# Laboratório 7 — Ver informações do sistema

## Comando:

```cmd
systeminfo
```

Verificar:

* Versão Windows
* Memória
* Processador
* Atualizações

---

# Laboratório 8 — Verificar integridade do sistema

## Comando:

```cmd
sfc /scannow
```

Objetivo:

Encontrar e corrigir arquivos corrompidos do Windows.

---

# Evidências

Adicionar na pasta:

```text
evidencias/windows/
```

Salvar:

* Print criação de usuário
* Print permissões
* Print Gerenciador de Tarefas
* Print Serviços
* Print comandos executados

---

# Problemas simulados

## Caso 1 — Usuário sem permissão

Investigação:

* Verificar usuário
* Verificar grupo
* Verificar permissões

---

## Caso 2 — Computador lento

Investigação:

* Processos
* Memória
* Inicialização

---

## Caso 3 — Sem internet

Investigação:

* IP
* Gateway
* DNS

---

## Evidência — Processos

Foi realizada análise dos processos em execução utilizando o Gerenciador de Tarefas do Windows.

Foram observados:

- Consumo de CPU
- Consumo de memória
- Utilização de disco
- Atividade de rede

Evidência:

[processos](../evidencias/windows/processos.png)

---

## Evidência — Serviços

Foi realizada análise dos serviços do Windows através da ferramenta services.msc.

Foram observados:

* Serviços em execução
* Tipo de inicialização
* Dependências de serviços

Exemplos analisados:

* Windows Update
* DHCP Client
* Print Spooler

Evidência:

[servicos](../evidencias/windows/servicos.png)

---

## Evidência — Comandos de Diagnóstico

Foram executados comandos administrativos utilizados em suporte técnico para diagnóstico de rede e sistema operacional.

Comandos executados:

* ipconfig
* ping google.com
* tracert google.com
* nslookup google.com
* systeminfo
* sfc /scannow

Objetivos:

* Verificar configuração de rede
* Testar conectividade
* Consultar DNS
* Identificar informações do sistema
* Verificar integridade do Windows

Evidências salvas na pasta:

[comandos](../evidencias/windows/comandos)

---


# Aprendizados

Neste laboratório foram praticados conceitos de administração Windows, usuários, permissões, processos, serviços e diagnóstico de problemas comuns em suporte técnico.