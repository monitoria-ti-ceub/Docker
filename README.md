# Docker

> Author: Jess Saito Forster (Linux | Pitaco)
> Documentação para Oficinas de Docker

## Plano de Ensino

### 1. Fundamentos de Computação e Sistemas Operacionais

- O que são hardware, firmware, kernel, sistema operacional e espaço de usuário
- O papel do sistema operacional na comunicação entre programas, memória, processador, dispositivos e armazenamento
- A diferença entre programa, processo, serviço, daemon, thread e tarefa
- O que são memória virtual, descritores de arquivo, sockets e chamadas de sistema
- Como arquivos, diretórios, permissões, usuários e grupos organizam o ambiente de execução
- O que são cliente, servidor, endereço IP, porta e protocolo
- Como aplicações dependem de bibliotecas, arquivos de configuração, variáveis de ambiente e serviços externos
- A relação entre desenvolvimento, teste, homologação e produção
- Porquê uma aplicação pode funcionar em um ambiente e falhar em outro
- Os conhecimentos de Linux e redes para Docker

### 2. O Problema de Empacotamento e Implantação de Aplicações

- O que significa instalar, configurar, executar, atualizar e remover uma aplicação
- Dependências diretas, indiretas e transitivas
- Conflitos entre versões de bibliotecas e runtimes
- Diferenças entre o ambiente do desenvolvedor e o ambiente de produção
- Configurações implícitas e dependências não documentadas
- Processos manuais de implantação e suas fontes de erro
- Reprodutibilidade e consistência entre ambientes
- O problema de "funciona na minha máquina"
- Empacotamento de aplicação, runtime, bibliotecas e configuração
- Porquê containers surgiram como uma solução para problemas de distribuição e isolamento

### 3. Containers, Máquinas Virtuais e Processos

- O que é um container
- O que é uma máquina virtual
- O que é virtualizado em uma máquina virtual e o que é isolado em um container
- Hipervisor, sistema convidado e kernel convidado
- Processo isolado e compartilhamento do kernel do host
- Inicialização, consumo de recursos, densidade e portabilidade
- Limites de segurança de cada modelo
- Quando utilizar máquinas virtuais, containers ou os dois em conjunto
- Porquê um container não é uma mini máquina virtual
- Como a diferença entre isolamento e virtualização afeta segurança, compatibilidade e operação

### 4. O Ecossistema Docker

- O que é Docker e quais problemas a plataforma resolve
- A diferença entre Docker Inc., projeto Moby e padrões abertos
- Docker Engine
- Docker CLI
- Docker Desktop
- Docker Compose
- Docker BuildKit e Docker Buildx
- Docker Hub e registros privados
- A relação entre Docker, OCI, containerd e runc
- A diferença entre produto, componente, padrão, ferramenta e serviço
- Quais partes do ecossistema são necessárias em desenvolvimento e produção

### 5. Instalação e Preparação do Ambiente

- Instalação do Docker Engine em Linux
- Instalação do Docker Desktop no Windows e no macOS
- Uso do WSL 2 com Docker Desktop
- Virtualização utilizada pelo Docker Desktop
- Verificação da instalação com `docker version` e `docker info`
- Serviço do Docker e inicialização do daemon
- Permissões do socket Docker
- O grupo `docker` e suas implicações de segurança
- Docker rootful e Doocker rootless
- Canais de atualização e compatibilidade de versões
- Configuração inicial e segura
- Preparação de um ambiente descartável para experimentação

### 6. Comandos e Objetos Docker

- O que é uma imagem
- O que é um container
- O que é um volume
- O que é uma rede Docker
- O que é um registro
- O que são repositório, tag e digest
- Uso de `docker pull`
- Uso de `docker image ls`
- Uso de `docker run`
- Uso de `docker ps` e `docker ps -a`
- Uso de `docker logs`
- Uso de `docker exec`
- Uso de `docker stop`, `docker rm` e `docker rmi`
- Diferença entre criar, iniciar, interromper e remover um container
- Limpeza segura dos recursos utilizados
