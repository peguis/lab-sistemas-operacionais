# Usuários e Permissões no Linux

## Introdução

O gerenciamento de usuários e permissões é uma parte fundamental do Linux.

Em ambientes de infraestrutura, controlar quem pode acessar arquivos e executar comandos ajuda a manter segurança e organização dos sistemas.

---

# Usuário no Linux

Todo usuário no Linux possui uma conta própria.

Cada usuário possui:

* Nome de usuário
* Identificador (UID)
* Grupo principal
* Diretório pessoal
* Permissões

Exemplo:

```bash
pedro
```

---

# Usuário Root

O root é o usuário administrador do Linux.

Ele possui controle total sobre o sistema.

Pode:

* Alterar arquivos protegidos
* Instalar programas
* Criar usuários
* Modificar configurações
* Gerenciar serviços

Por possuir muitos privilégios, deve ser utilizado com cuidado.

---

# Usuário comum

Usuários comuns possuem permissões limitadas.

Podem:

* Criar arquivos próprios
* Executar programas permitidos
* Utilizar o sistema

Normalmente não podem alterar configurações críticas sem autorização.

---

# Grupos

Grupos permitem organizar usuários e facilitar permissões.

Exemplo:

Grupo:

```text
desenvolvimento
```

Usuários:

```text
pedro
ana
joao
```

Todos podem receber as mesmas permissões.

---

# Ver usuários no Linux

Comando:

```bash
cat /etc/passwd
```

Exibe usuários cadastrados no sistema.

---

# Ver usuário atual

Comando:

```bash
whoami
```

Retorna o usuário conectado.

Exemplo:

```text
pedro
```

---

# Permissões de arquivos

O Linux utiliza três tipos principais de permissões:

## Leitura (r)

Permite visualizar o conteúdo.

Exemplo:

Ler um arquivo.

---

## Escrita (w)

Permite modificar o conteúdo.

Exemplo:

Editar um arquivo.

---

## Execução (x)

Permite executar um arquivo.

Exemplo:

Executar um script.

---

# Estrutura das permissões

Exemplo:

```text
-rwxr-xr--
```

Divisão:

```text
rwx | r-x | r--
```

Representa:

## Usuário

```text
rwx
```

Pode:

* Ler
* Alterar
* Executar

## Grupo

```text
r-x
```

Pode:

* Ler
* Executar

## Outros usuários

```text
r--
```

Pode:

* Ler

---

# Alterando permissões (chmod)

O comando chmod altera permissões.

Exemplo:

```bash
chmod 755 arquivo.sh
```

Significado:

Usuário:

```text
7 = rwx
```

Grupo:

```text
5 = r-x
```

Outros:

```text
5 = r-x
```

---

# Alterando proprietário (chown)

O comando chown altera o dono de um arquivo.

Exemplo:

```bash
chown pedro arquivo.txt
```

---

# Executando comandos como administrador

O comando sudo permite executar ações administrativas.

Exemplo:

```bash
sudo apt update
```

O sistema solicita permissão administrativa.

---

# Princípio do menor privilégio no Linux

Assim como no Windows, o Linux utiliza o conceito de menor privilégio.

Cada usuário deve possuir apenas os acessos necessários.

Benefícios:

* Maior segurança
* Menor risco de alterações indevidas
* Redução de impacto de ataques

---

# Situações comuns no suporte

## Usuário sem acesso a arquivo

Verificar:

* Permissões
* Proprietário
* Grupo

## Aplicação sem permissão

Verificar:

* Usuário que executa o serviço
* Permissões do diretório

## Erro ao executar comando

Verificar:

* Necessidade de sudo
* Permissões do usuário

---

# Aprendizados

Neste estudo foram abordados usuários, grupos, permissões, root, sudo e controle de acesso no Linux, conhecimentos essenciais para suporte técnico e administração de sistemas.
