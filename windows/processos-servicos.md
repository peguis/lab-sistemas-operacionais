# Processos e Serviços no Windows

## Introdução

No Windows, processos e serviços são componentes responsáveis pelo funcionamento do sistema operacional e dos aplicativos.

Para um profissional de suporte técnico, entender esses conceitos é importante para identificar problemas de desempenho, falhas de programas e serviços indisponíveis.

---

# O que são processos?

Um processo é um programa ou tarefa que está sendo executado pelo sistema operacional.

Exemplos:

* Navegador aberto
* Editor de texto
* Antivírus
* Aplicativos do sistema

Cada processo utiliza recursos do computador como:

* CPU
* Memória RAM
* Disco
* Rede

---

# Gerenciador de Tarefas

O Gerenciador de Tarefas é uma ferramenta do Windows usada para monitorar e controlar processos.

Pode ser aberto pelo atalho:

```text
CTRL + SHIFT + ESC
```

Permite visualizar:

* Aplicativos abertos
* Processos em segundo plano
* Uso de CPU
* Uso de memória
* Uso de disco
* Uso da rede

---

# Diagnóstico usando processos

Um analista de suporte pode utilizar processos para identificar problemas.

Exemplos:

## Computador lento

Verificar:

* CPU em 100%
* Memória RAM cheia
* Aplicativo consumindo muitos recursos

## Aplicativo travado

Verificar:

* Processo não respondendo
* Consumo excessivo de recursos

Ações possíveis:

* Encerrar processo
* Reiniciar aplicação
* Analisar causa do problema

---

# O que são serviços do Windows?

Serviços são programas executados em segundo plano que permitem que funções do sistema funcionem.

Eles podem iniciar:

* Automaticamente com o Windows
* Manualmente
* Quando necessário

Exemplos:

* Windows Update
* Firewall do Windows
* Spooler de Impressão
* Serviços de rede

---

# Gerenciamento de Serviços

O Windows possui uma ferramenta chamada:

```text
services.msc
```

Ela permite:

* Iniciar serviços
* Parar serviços
* Reiniciar serviços
* Alterar inicialização

Tipos de inicialização:

## Automático

O serviço inicia junto com o sistema.

Exemplo:

Firewall.

---

## Manual

O serviço inicia apenas quando necessário.

---

## Desativado

O serviço não pode iniciar.

---

# Serviços importantes no suporte

## Windows Update

Responsável pelas atualizações do sistema.

Problemas:

* Sistema desatualizado
* Falhas de segurança

---

## Firewall do Windows

Controla conexões de rede.

Problemas:

* Bloqueio de comunicação
* Aplicativos sem acesso à rede

---

## Spooler de Impressão

Gerencia filas de impressão.

Problemas:

* Impressora travada
* Documentos presos na fila

---

# Inicialização do Windows

Alguns programas iniciam automaticamente quando o computador liga.

Exemplos:

* Antivírus
* Aplicativos de nuvem
* Programas instalados pelo usuário

Muitos programas iniciando podem causar:

* Inicialização lenta
* Maior uso de memória

---

# Ferramentas de diagnóstico

## Gerenciador de Tarefas

Usado para:

* Processos
* Desempenho
* Inicialização

## Monitor de Recursos

Comando:

```text
resmon
```

Permite análise detalhada de:

* CPU
* Memória
* Disco
* Rede

## Visualizador de Eventos

Comando:

```text
eventvwr
```

Usado para analisar:

* Erros
* Avisos
* Falhas do sistema

---

# Situações comuns no suporte técnico

Problemas:

* Computador lento
* Aplicativo travando
* Serviço parado
* Impressora sem funcionar
* Atualização falhando

Fluxo básico:

1. Identificar o problema
2. Verificar processos e serviços
3. Analisar erros
4. Aplicar correção
5. Testar novamente

---

# Aprendizados

Neste estudo foram abordados processos, serviços, ferramentas administrativas e técnicas de diagnóstico no Windows, conhecimentos essenciais para atuação em suporte técnico e infraestrutura.
