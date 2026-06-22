# Comandos Linux

## Introdução

Os comandos Linux são utilizados para administrar o sistema através do terminal.

Em suporte técnico e infraestrutura, o terminal é uma ferramenta essencial para diagnóstico, configuração e manutenção de servidores.

---

# pwd

Mostra o diretório atual.

Comando:

```bash
pwd
```

Exemplo de retorno:

```text
/home/pedro
```

Uso:

Identificar onde o usuário está dentro do sistema.

---

# ls

Lista arquivos e diretórios.

Comando:

```bash
ls
```

Opções úteis:

```bash
ls -l
```

Mostra detalhes dos arquivos.

```bash
ls -la
```

Mostra arquivos ocultos também.

---

# cd

Utilizado para navegar entre diretórios.

Exemplo:

```bash
cd /home
```

Voltar um diretório:

```bash
cd ..
```

Ir para o diretório do usuário:

```bash
cd ~
```

---

# mkdir

Cria uma nova pasta.

Exemplo:

```bash
mkdir projeto
```

Uso:

Organização de arquivos.

---

# touch

Cria um arquivo vazio.

Exemplo:

```bash
touch arquivo.txt
```

---

# rm

Remove arquivos ou diretórios.

Remover arquivo:

```bash
rm arquivo.txt
```

Remover pasta:

```bash
rm -r pasta
```

Cuidado:

A exclusão normalmente não vai para lixeira.

---

# cp

Copia arquivos.

Exemplo:

```bash
cp arquivo.txt backup.txt
```

Copiar pasta:

```bash
cp -r pasta backup
```

---

# mv

Move ou renomeia arquivos.

Renomear:

```bash
mv antigo.txt novo.txt
```

Mover:

```bash
mv arquivo.txt /home/pedro
```

---

# cat

Mostra o conteúdo de arquivos.

Exemplo:

```bash
cat arquivo.txt
```

Uso:

Visualizar configurações e arquivos de texto.

---

# nano

Editor de texto no terminal.

Exemplo:

```bash
nano arquivo.txt
```

Usado para editar:

* Configurações
* Scripts
* Arquivos do sistema

---

# clear

Limpa a tela do terminal.

```bash
clear
```

---

# whoami

Mostra o usuário atual.

```bash
whoami
```

---

# id

Mostra informações do usuário.

```bash
id
```

Mostra:

* UID
* GID
* Grupos

---

# chmod

Altera permissões de arquivos.

Exemplo:

```bash
chmod 755 script.sh
```

Permissões:

* Leitura
* Escrita
* Execução

---

# chown

Altera o proprietário do arquivo.

Exemplo:

```bash
sudo chown pedro arquivo.txt
```

---

# sudo

Executa comandos como administrador.

Exemplo:

```bash
sudo apt update
```

Uso:

Executar tarefas administrativas.

---

# apt

Gerenciador de pacotes em sistemas Debian/Ubuntu.

Atualizar lista:

```bash
sudo apt update
```

Atualizar sistema:

```bash
sudo apt upgrade
```

Instalar programa:

```bash
sudo apt install programa
```

---

# ps

Mostra processos.

```bash
ps
```

Todos os processos:

```bash
ps aux
```

---

# top

Monitora processos em tempo real.

```bash
top
```

Analisa:

* CPU
* Memória
* Processos

---

# kill

Finaliza processos.

Exemplo:

```bash
kill 1234
```

Onde:

1234 = PID do processo

---

# systemctl

Gerencia serviços.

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

Reiniciar:

```bash
sudo systemctl restart ssh
```

---

# ip addr

Mostra informações de rede.

```bash
ip addr
```

Exibe:

* IP
* Interfaces
* Configuração de rede

---

# ping

Testa conectividade.

Exemplo:

```bash
ping google.com
```

Uso:

Verificar comunicação de rede.

---

# traceroute

Mostra o caminho até um destino.

Instalação:

```bash
sudo apt install traceroute
```

Uso:

```bash
traceroute google.com
```

---

# nslookup

Consulta DNS.

```bash
nslookup google.com
```

Uso:

Diagnóstico de resolução de nomes.

---

# df

Mostra uso do disco.

```bash
df -h
```

Exibe:

* Espaço usado
* Espaço livre

---

# du

Mostra tamanho de arquivos e pastas.

Exemplo:

```bash
du -sh pasta
```

---

# free

Mostra uso de memória RAM.

```bash
free -h
```

---

# Histórico de comandos

Mostra comandos utilizados:

```bash
history
```

---

# Exemplos em suporte técnico

## Verificar rede

```bash
ip addr
ping google.com
nslookup google.com
```

---

## Verificar serviço

```bash
systemctl status serviço
```

---

## Verificar desempenho

```bash
top
free -h
df -h
```

---

# Aprendizados

Os comandos Linux são ferramentas fundamentais para profissionais de suporte, infraestrutura e administração de servidores, permitindo realizar diagnósticos e manutenção diretamente pelo terminal.
