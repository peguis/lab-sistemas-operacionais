# Checklist — Evidências Práticas
## Lab Sistemas Operacionais

Objetivo:
Registrar evidências dos laboratórios realizados para demonstrar prática em Sistemas Operacionais, Infraestrutura e Suporte Técnico.

---

# 🪟 Windows Lab

## Usuários e Permissões

- [ ] Criar usuário de teste no Windows
- [ ] Tirar print da criação do usuário
- [ ] Identificar tipo da conta:
  - [ ] Administrador
  - [ ] Usuário padrão
- [ ] Tirar print das permissões

Salvar em:

evidencias/windows/


---

## Processos

- [ ] Abrir Gerenciador de Tarefas
- [ ] Mostrar processos ativos
- [ ] Mostrar uso de:
  - [ ] CPU
  - [ ] Memória
  - [ ] Disco

Salvar print:

evidencias/windows/processos.png


---

## Serviços

- [ ] Abrir services.msc
- [ ] Mostrar serviços do Windows
- [ ] Identificar serviço ativo

Exemplo:
- Windows Update
- Firewall
- Spooler

Salvar:

evidencias/windows/servicos.png


---

## Comandos Windows

Executar:

- [ ] ipconfig
- [ ] ping google.com
- [ ] tracert google.com
- [ ] nslookup google.com
- [ ] systeminfo
- [ ] sfc /scannow

Salvar:

evidencias/windows/comandos.png


---

# 🐧 Linux Lab

## Ambiente Linux

- [ ] Criar VM Ubuntu
- [ ] Tirar print do sistema funcionando

Salvar:

evidencias/linux/ubuntu.png


---

## Usuários Linux

Executar:

- [ ] adduser
- [ ] verificar usuário criado

Salvar:

evidencias/linux/usuarios.png


---

## Permissões Linux

Executar:

- [ ] ls -l
- [ ] chmod
- [ ] alterar permissão de arquivo

Salvar:

evidencias/linux/permissoes.png


---

## Processos Linux

Executar:

- [ ] ps aux
- [ ] top

Salvar:

evidencias/linux/processos.png


---

## Serviços Linux

Executar:

- [ ] systemctl status
- [ ] iniciar/parar serviço

Salvar:

evidencias/linux/servicos.png


---

# 🖥️ Virtualização

## Máquina Virtual

- [ ] Criar VM no VirtualBox
- [ ] Mostrar configurações:
  - [ ] Memória RAM
  - [ ] Disco
  - [ ] Sistema operacional

Salvar:

evidencias/virtualizacao/vm.png


---

# 🐳 Docker

## Container

- [ ] Instalar Docker
- [ ] Executar docker --version
- [ ] Baixar imagem
- [ ] Criar container
- [ ] Mostrar container ativo

Comandos:

docker --version

docker images

docker ps


Salvar:

evidencias/docker/docker.png


---

# README

Adicionar:

- [ ] Fotos no README
- [ ] Explicar cada laboratório
- [ ] Atualizar seção "Evidências práticas"


---

# Finalização

- [ ] git add .
- [ ] git commit
- [ ] git push

Projeto finalizado:
- [ ] Documentação
- [ ] Prática
- [ ] Evidências
- [ ] GitHub atualizado