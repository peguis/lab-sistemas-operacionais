# Usuários e Permissões no Windows

## Introdução

O gerenciamento de usuários e permissões é uma parte importante da administração de sistemas Windows.

Em ambientes corporativos, controlar quem pode acessar arquivos, programas e configurações ajuda a manter a segurança e evita alterações indevidas.

---

# Tipos de usuários no Windows

## Usuário Administrador

O administrador possui permissões elevadas no sistema.

Pode realizar ações como:

* Instalar programas
* Alterar configurações do sistema
* Criar e remover usuários
* Modificar permissões
* Alterar configurações de segurança

Esse tipo de conta deve ser utilizado com cuidado, pois possui maior acesso ao computador.

---

## Usuário Padrão

O usuário padrão possui permissões limitadas.

Pode:

* Utilizar programas
* Acessar arquivos permitidos
* Navegar na internet
* Realizar atividades comuns

Não pode normalmente:

* Instalar softwares sem autorização
* Alterar configurações críticas
* Modificar outros usuários

---

# Grupos de usuários

O Windows utiliza grupos para facilitar o gerenciamento de permissões.

Exemplos:

## Administradores

Grupo que possui controle completo do sistema.

## Usuários

Grupo com permissões comuns.

## Usuários remotos

Usuários autorizados a acessar o computador remotamente.

---

# Permissões de arquivos e pastas

O Windows utiliza permissões para controlar o acesso aos recursos.

Principais permissões:

## Controle Total

Permite:

* Ler
* Alterar
* Excluir
* Modificar permissões

## Modificar

Permite:

* Alterar arquivos
* Excluir arquivos

## Leitura e Execução

Permite:

* Abrir arquivos
* Executar programas

## Leitura

Permite apenas visualizar arquivos.

## Gravação

Permite criar ou modificar arquivos.

---

# NTFS e permissões

O NTFS (New Technology File System) é o sistema de arquivos padrão utilizado pelo Windows.

Ele permite aplicar controle de acesso aos arquivos.

Exemplo:

Uma pasta pode ter:

Usuário Pedro:

* Leitura
* Gravação

Usuário Visitante:

* Somente leitura

---

# Princípio do menor privilégio

O princípio do menor privilégio significa que cada usuário deve possuir somente as permissões necessárias para executar sua função.

Exemplo:

Um funcionário que utiliza apenas um sistema interno não precisa ter acesso de administrador.

Benefícios:

* Reduz riscos de segurança
* Evita alterações acidentais
* Diminui impacto de malware

---

# Controle de Conta de Usuário (UAC)

O UAC é um recurso de segurança do Windows.

Ele solicita confirmação quando uma ação necessita de privilégios administrativos.

Exemplos:

* Instalação de programas
* Alteração de configurações importantes

---

# Usuários em ambientes corporativos

Em empresas, os usuários normalmente são administrados por ferramentas como:

* Active Directory
* Políticas de Grupo (GPO)
* Controle centralizado de permissões

O objetivo é manter:

* Segurança
* Organização
* Padronização

---

# Situações comuns no suporte técnico

Problemas relacionados a usuários e permissões:

* Usuário sem acesso a uma pasta
* Programa bloqueado por permissão
* Conta bloqueada
* Usuário sem privilégio necessário

Procedimento do suporte:

1. Identificar o usuário
2. Verificar permissões
3. Validar necessidade de acesso
4. Aplicar correção adequada

---

# Aprendizados

Neste estudo foram abordados conceitos de usuários, grupos, permissões, NTFS e boas práticas de controle de acesso no Windows, conhecimentos essenciais para suporte técnico e infraestrutura.
