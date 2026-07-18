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

### 7. Processos Linux e Chamadas de Sistema

- O que acontece quando um programa é executado
- PID, PPID e árvore de processos
- Processos pai, filho, órfão e zombie
- Modo usuário e modo kernel
- O que são chamadas de sistema
- Como aplicações solicitam recursos ao kernel
- Descritores de arquivo e streams
- `stdin`, `stdout` e `stderr`
- Sinais e controle de processos
- O diretório `/proc`
- Ferramentas como `ps`, `top`, `htop`, `pstree` e `kill`
- Como processos de container aparecem no host
- Porquê processos são importantes para container

### 8. Namespaces e Isolamento

- O que é um namespace do Linux
- Namespace de PID
- Namespace de mount
- Namespace de network
- Namespace de UTS
- Namespace de IPC
- Namespace de usuário
- Namespace de cgroup
- Namespace de tempo
- Como um processo pode ter uma visão diferente do mesmo sistema
- Como namespaces isolam nomes, interfaces, processos, mounts e identidades
- Como inspecionar namespaces com `isns` e `/proc`
- Uso de `unshare` e `nsenter`
- O que namespaces isolam e o que é compartilhado

### 9. cgroups e Controle de Recursos

- O que são control groups
- A diferença entre cgroups v1 e cgroups v2
- Hierarquias e controladores
- Controle e contabilização de CPU
- Controle e contabilização de memória
- Controle de entrada e saída
- Limite de quantidade de processos
- Throttling e contenção
- O que é pressão de recursos
- Como o kernel associa processos a cgroups
- Como Docker cria e configura cgroups
- A diferença entre isolamento de visibilidade e limitação de consumo
- Porquê um container sem limites pode afetar outros workloads e o host

### 10. Capabilities, seccomp e Linux Security Modules

- O modelo de usuário root
- O que são Linux capabilities
- Como os poderes de root podem ser divididos
- Capabilities permitidas, efetivas, herdáveis, bounding e ambient
- Remoção e adição de capabilities em containers
- O que é seccommp
- Filtragem de chamadas de sistema
- Perfis seccomp e comportamento do Docker
- O que são Linux Security Modules
- AppArmor
- SELinux
- Perfis, labels, domínios e políticas
- Diferença entre autenticação, autorização e confinamento
- Defesa aplicada a containers

### 11. OCI, containerd e runc

- O problema da interoperabilidade entre ferramentas de containers
- O papel da Open Container Initiative
- OCI Image Specification
- OCI Runtime Specification
- OCI Distribution Specification
- O que é um bundle OCI
- O arquivo `config.json` de runtime
- O root filesystem de um bundle
- A função do Docker Engine
- A função do containerd
- A função do shim
- A função do runc
- Runtime de alto nível e runtime de baixo nível
- Como um pedido do DOcker chegar ao kernel
- Alternativas como crun, gVisor e Kata Containers

### 12. Arquitetura do Docker Engine

- Arquitetura cliente-servidor
- O processo `dockerd`
- O Docker CLI como cliente da API
- Comunicação por socket Unix
- Comunicação por named pipe no Windows
- Comunicação remota por SSH ou TLS
- Docker REST API
- Negociação de versão da API
- Objetos administrados pelo daemon
- Estados internos de containers
- Eventos do daemon
- Contextos Docker
- Diretório de dados do Docker
- COnfiguração por `daemon.json`
- Como acompanhar uma ação da CLI até o efeito no runtime

### 13. Imagens, Camadas e Conteúdo Endereçável

- O que uma imagem contém e o que não contém
- Configuração da imagem
- Manifest da imagem
- OCI image index
- Blobs e media types
- Camadas de filesystem
- Digests criptográficos
- DiffID e digest do conteúdo comprimido
- Conteúdo endereçável
- Verificação de integridade
- Deduplicação de camadas
- Compartilhamento de camadas entre imagens
- Relação entre histórico de build e camadas
- Tags mutáveis e digests imutáveis
- Como inspecionar a estrutura interna de uma imagem

### 14. Union Filesystems e Camada Gravável

- O que é um sistema de arquivos de união
- OverlayFS
- Lower directories, upper directory, work directory e merged directory
- Copy-on-write
- Copy-up
- Whiteouts
- Camadas read-only
- Camada gravável do container
- Diferença entre imagem e estado de execução
- Custos de alterar arquivos existentes
- Espaço compartilhado e espaço exclusivo
- Storage drivers
- Limitações em diferentes sistemas operacionais
- Porquê dados persistentes não devem depender da camada gravável


### 15. Dockerfile

- O que é um Dockerfile
- Contexto de build
- Uso de `.dockerignore`
- Instrução `FROM`
- Instrução `RUN`
- Instrução `COPY`
- Diferença entre `COPY` e `ADD`
- Instruções `ENV` e `ARG`
- Instrução `WORKDIR`
- Instrução `USER`
- Instrução `EXPOSE`
- Instruções `CMD` e `ENTRYPOINT`
- Forma shell e forma exec
- O efeito das instruções sobre camadas e cache
- Construção com `docker build`

### 16. Dockerfile: Boas Práticas

- Ordenação de instruções para reutilização de cache
- Separação entre dependências e código da aplicação
- Builds multi-stage
- Estágios nomeados
- Cópia de artefatos entre estágios
- Imagens de compilação e imagens de execução
- Execução como usuário não root
- Ownership e permissões em `COPY`
- `HEALTHCHECK`
- `STOPSIGNAL`
- `SHELL`
- Herança de `ENTRYPOINT` e `CMD`
- Redução de tamanho sem destruir a capacidade de diagnóstico
- Linters e revisão de Dockerfiles
- Padrões inseguros e porquê devem ser evitados

### 17. BuildKit, Buildx e Grafos de Build

- Limitações do builder clássico
- Arquitetura do BuildKit
- O conceito de Low-Level Build
- Grafos acíclicos direcionados
- Execução paralela de etapas independentes
- Frontends de build
- Versões de sintaxe do Dockerfile
- Builders do Buildx
- Drivers `docker`, `docker-container`, `kubernetes` e remoto
- Cache interno e cache externo
- Importação e exportação de cache
- Cache mounts
- Secret mounts
- SSH mounts
- Bind mounts durante o build
- Exportadores de imagem, OCI, diretório e tar

### 18. Builds Reproduzíveis, Herméticos e Mínimos

- O que é reprodutibilidade
- O que é determinismo
- O que é hermeticidade
- Fixação de versões
- Uso de digests para imagens-base
- Lockfiles de dependências
- Fontes externas de não determinismo
- Timestamps, locale, timezone e ordenação
- Imagens `scratch`
- Imagens distroless
- Imagens slim e bases completas
- Compilação estática e dinâmica
- glibc e musl
- Superfície de ataque e depurabilidade
- Teste de artefatos reproduzíveis

### 19. Imagens Multi-Arquitetura

- Arquitetura de processador e plataforma
- Diferença entre `linux/amd64`, `linux/arm64` e outras plataformas
- Variants de arquitetura
- OCI image index e manifest list
- Buildx com múltiplas plataformas
- Compilação cruzada
- Emulação por QEMU
- Builders nativos
- Uso de argumentos automáticos como `BUILDPLATFORM` e `TARGETPLATFORM`
- Compatibilidade de binários e bibliotecas
- Imagens diferentes sob a mesma referência
- Teste em arquiteturas distintas
- Custos e limitações da emulação
- Publicação de imagens multi-arquitetura

### 20. Registros, Repositórios, Tags e Digests

- O que é um registro OCI
- O que é um repositório dentro do registro
- Namespaces e nomes completos de imagem
- Tags e mutabilidade
- Digests e identidade do conteúdo
- Referências por tag e por digest
- Fluxo de `docker pull`
- Fluxo de `docker push`
- Manifests e blobs
- Upload de camadas
- Deduplicação e mount de blobs
- Autenticação e autorização
- Tokens e escopos
- Registros públicos e privados
- Promoção de artefatos sem reconstrução

### 21. Operação e Segurança de Registros

- Implantação de registro privado
- Certificados TLS
- Autenticação de usuários e robôs
- Credenciais de registro
- Controle de acesso por repositório
- Tags imutáveis
- Retenção de artefatos
- Garbage collection
- Exclusão segura de manifests
- Mirrors
- Pull-through cache
- Replicação entre registros
- Quarentena e scanning
- Alta disponibilidade
- Operação em ambientes desconectados

### 22. Ciclo de Vida de Containers

- Diferença entre `create`, `start` e `run`
- Estados created, running, paused, restarting, exited e dead
- Modo foreground e modo detached
- Uso de terminal interativo
- Stdin aberto e TTY
- Pause e unpause
- Stop e kill
- Reinício manual e automático
- Exit codes
- Remoção e opção `--rm`
- Políticas de reinício
- Health status
- Eventos de ciclo de vida
- Inspeção de estado
- Limpeza sem perda acidental de dados

### 23. PID 1, Sinais e Encerramento Gracioso

- O significado do processo 1 dentro do namespace de PID
- Comportamentos especiais de PID 1
- Entrega e tratamento de sinais
- `SIGTERM`, `SIGINT`, `SIGKILL`, `SIGHUP` e outros sinais relevantes
- Forma shell e perda de propagação de sinais
- Forma exec e execução direta da aplicação
- Processos filhos e reaping
- Processos zombies
- Uso de init mínimo
- `docker stop` e período de tolerância
- `STOPSIGNAL`
- Encerramento de conexões
- Finalização de filas e transações
- Shutdown idempotente
- Testes de encerramento gracioso

### 24. Redes Docker: Pacotes e Namespaces

- Modelo TCP/IP e relação com o modelo OSI
- Ethernet, endereços MAC e ARP
- IPv4 e IPv6
- ICMP
- TCP e UDP
- Endereços, portas e conexões
- Network namespaces
- Interfaces virtuais veth
- Bridges Linux
- Tabelas de roteamento
- Gateway padrão
- Netfilter, iptables e nftables
- NAT, DNAT e SNAT
- Captura de pacotes
- Caminho de um pacote entre host, container e rede externa

### 25. Drivers de Rede e Publicação de Portas

- Rede bridge padrão
- Redes bridge definidas pelo usuário
- Driver host
- Driver none
- Redes overlay
- Driver macvlan
- Driver ipvlan
- Publicação com `-p` e `--publish`
- Bind em endereços específicos
- Portas expostas e portas publicadas
- Comunicação container-container
- Comunicação host-container
- Hairpin NAT
- MTU e fragmentação
- Diferenças de rede em Docker Desktop e rootless

### 26. DNS, Descoberta de Serviços, Proxies e Ingress

- Como funciona a resolução de nomes
- `/etc/hosts`
- `/etc/resolv.conf`
- DNS recursivo e autoritativo
- DNS embutido do Docker
- Nomes de serviço e aliases
- Descoberta de serviços
- Balanceamento de carga
- Forward proxy
- Reverse proxy
- Gateways
- Ingress de camada 4 e camada 7
- TLS e terminação TLS
- SNI e certificados
- Timeouts, retries, sticky sessions e circuit breaking

### 27. Armazenamento: Volumes, Bind Mounts e tmpfs

- Efemeridade da camada gravável
- Volumes nomeados
- Volumes anônimos
- Bind mounts
- Montagens tmpfs
- Sintaxes `--mount` e `-v`
- Ciclo de vida de um volume
- Ownership e permissões
- Mapeamento de UID e GID
- SELinux labels em mounts
- Mount propagation
- Volume drivers
- Backup e restauração
- Migração de dados
- Desempenho e segurança de cada modelo

### 28. Sistemas com Estado e Bancos de Dados

- O que diferencia sistemas stateless e stateful
- Durabilidade
- Consistência
- Transações e propriedades ACID
- Buffers, page cache e `fsync`
- Write-ahead log
- Crash consistency
- Backups lógicos e físicos
- Snapshots consistentes
- Quiesce da aplicação
- Replicação
- Failover
- Objetivos RPO e RTO
- Testes de restauração
- Riscos de executar bancos de dados

### 29. Configuração, Variáveis, Segredos e Identidade

- Separação entre código e configuração
- Argumentos de linha de comando
- Variáveis de ambiente
- Arquivos de configuração
- Arquivos `.env`
- Precedência de configuração
- Diferença entre configuração comum e segredo
- Riscos de segredos em imagens, variáveis e logs
- Secrets montados como arquivos
- Docker secrets e configs
- Credenciais de registro
- Certificados e PKI
- Identidade de workload
- Tokens de curta duração
- Rotação, revogação e auditoria

### 30. Limites de CPU, Memória, I/O e Processos

- CPU shares e pesos relativos
- CPU quota e period
- Afinidade e cpuset
- Throttling de CPU
- Limites de memória
- Reservas de memória
- Swap
- Page cache
- OOM killer
- Exit code associado a encerramento por memória
- Pesos e limites de I/O
- Limite de PIDs
- NUMA
- Pressure Stall Information
- Diagnóstico de contenção e noisy neighbors

### 31. Docker Compose: Fluxos Diários

- O que é Docker Compose
- Compose Specification
- Projeto Compose
- Services
- Networks
- Volumes
- Configs
- Secrets
- Arquivo `compose.yaml`
- Interpolação de variáveis
- `docker compose up` e `down`
- `build`, `pull`, `run`, `exec`, `logs` e `config`
- Dependências entre serviços
- Health checks
- Profiles e nomes de projeto

### 32. Arquitetura de Aplicações com Compose

- Decomposição de aplicações em serviços
- Redes separadas por responsabilidade
- Persistência por serviço
- Reverse proxy e gateway
- Jobs de inicialização e migração
- Arquivos Compose múltiplos
- Merge e override
- Modularização e include
- Profiles por cenário
- Scaling local
- Ambientes de desenvolvimento, integração e demonstração
- Observabilidade local
- Limites de alta disponibilidade
- Limites de scheduling e rollout
- Quando Compose é suficiente e quando um orquestrador é necessário

### 33. Docker Desktop, Dev Containers e Experiência do Desenvolvedor

- Arquitetura interna do Docker Desktop
- Docker Desktop no Windows com WSL 2
- Docker Desktop no macOS
- Máquina virtual utilitária
- Compartilhamento e sincronização de arquivos
- Desempenho de bind mounts
- Hot reload
- Dev Container Specification
- Ambientes de desenvolvimento em containers
- Integração com editores e IDEs
- Debugging remoto
- Encaminhamento de portas
- Caches de dependências
- Padronização do ambiente da equipe
- Diferença entre conveniência de desenvolvimento e fidelidade de produção

### 34. Testes com Containers e Dependências Efêmeras

- Testes unitários, de integração, de contrato e end-to-end
- Pirâmide e troféu de testes
- Dependências descartáveis
- Bancos, filas e serviços efêmeros
- Testcontainers
- Fixtures e seed de dados
- Migrações de banco durante testes
- Redes isoladas por suíte
- Health e readiness
- Paralelismo
- Determinismo
- Controle de relógio e aleatoriedade
- Coleta de logs em falhas
- Limpeza automática
- Redução de testes instáveis

### 35. CI/CD, Build, Release e Promoção

- Integração contínua
- Entrega e implantação contínuas
- Runners e agentes de pipeline
- Docker-in-Docker
- Montagem do socket Docker
- Builders remotos
- Cache de build em CI
- Autenticação em registros
- Tags baseadas em commit e release
- Promoção por digest
- Construir uma vez e promover o mesmo artefato
- Testes e scanning de imagens
- Assinaturas e attestations
- Estratégias rolling, blue-green e canary
- Rollback e auditoria de releases

### 36. Segurança de Containers e Hardening

- Modelagem de ameaças
- Ativos, adversários e fronteiras de confiança
- Exposição do Docker daemon
- Riscos do socket Docker
- Execução como root
- Rootless e user namespaces
- Princípio do menor privilégio
- Remoção de capabilities
- Seccomp
- AppArmor e SELinux
- Filesystem somente leitura
- Restrição de dispositivos
- Riscos de `--privileged`
- Segmentação de rede
- Atualizações, auditoria e controles compensatórios

### 37. Segurança da Cadeia de Suprimentos

- Ameaças à cadeia de dependências e imagens
- CVEs, severidade e explorabilidade
- Scanning de imagens
- Falsos positivos e contexto de risco
- Software Bill of Materials
- Formatos SPDX e CycloneDX
- Proveniência de build
- Attestations
- SLSA
- Assinatura de imagens
- Sigstore e Cosign
- Identidade keyless
- OCI referrers
- Verificação antes da implantação
- Políticas, exceções, revogação e promoção confiável

### 38. Observabilidade, Logs, Métricas, Traces e Eventos

- Diferença entre monitoramento e observabilidade
- Logs em `stdout` e `stderr`
- Logging drivers
- Rotação e retenção de logs
- Logs estruturados
- Métricas de aplicação
- Métricas do Docker daemon
- Métricas de cgroups
- Latência, tráfego, erros e saturação
- Tracing distribuído
- Propagação de contexto
- Eventos Docker
- Correlação entre sinais
- Profiling e eBPF
- Alertas, dashboards, cardinalidade, sampling e custo

### 39. Diagnóstico, Desempenho e Confiabilidade

- Método científico de diagnóstico
- Definição do sintoma e do impacto
- Construção de timeline
- Coleta e preservação de evidências
- Uso de `inspect`, `events`, `logs`, `stats` e `top`
- Diagnóstico de processos, sinais e exit codes
- Diagnóstico de DNS, rotas, portas e pacotes
- Diagnóstico de mounts, permissões e volumes
- Diagnóstico de CPU, memória, OOM e I/O
- Latência, throughput, utilização e saturação
- Benchmarks reproduzíveis
- Percentis e variabilidade
- Planejamento de capacidade
- Health checks, timeouts, retries e backoff
- SLI, SLO, error budget, incidentes, runbooks e postmortems

### 40. Orquestração, Plataformas, Internals e Pesquisa

- Docker Swarm, managers, workers, serviços e tasks
- Consenso Raft, quorum e recuperação
- Redes overlay e routing mesh
- Atualizações, rollback, placement, configs e secrets no Swarm
- Arquitetura do Kubernetes
- Pods, Deployments, StatefulSets, DaemonSets, Jobs e Services
- Ingress, Gateway API, volumes, requests, limits, probes e RBAC
- Relação entre Kubernetes, CRI, containerd, CNI e CSI
- Migração de aplicações Compose para orquestradores
- Engenharia de plataformas, golden paths, self-service e multi-tinancy
- Operação de frotas, upgrades, backup e recuperação de engines
- Docker remoto, contexts, APIs, SDKs, plugins e extensões
- Windows Containers, WSL 2, macOS, edge, GPU, HPC e ambientes air-gapped
- Internals de containerd, shims, snapshotters, content stores, leases e garbage collection
- Containers, portabilidade, limites da abstração, antipatrones e fronteiras de pesquisa
