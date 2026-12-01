# Golang CI Sample

![Go](https://img.shields.io/badge/Go-1.17%20%7C%201.18-00ADD8?logo=go&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI-2088FF?logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Hub-2496ED?logo=docker&logoColor=white)

Projeto de demonstração de uma **esteira de Integração Contínua (CI)** para uma aplicação em **Go**, usando **GitHub Actions**. A cada Pull Request a pipeline roda os testes automatizados em mais de uma versão do Go, executa a aplicação e, se tudo passar, gera a imagem Docker e publica no **Docker Hub**.

A aplicação é propositalmente simples (uma função de soma com teste unitário) para deixar o foco na automação da esteira.

## O que o projeto demonstra

- **Testes automatizados** com o pacote nativo `testing` do Go.
- **Build matrix**: os mesmos testes rodam em paralelo no **Go 1.17** e no **Go 1.18**.
- **Build multiplataforma** com Docker Buildx e QEMU.
- **Publicação automática da imagem** no Docker Hub, com credenciais guardadas em GitHub Secrets.
- **Fluxo de trabalho com Git Flow**: o desenvolvimento é feito em branches `feature/*` e integrado à branch `develop` via Pull Request.

## Fluxo da pipeline

```
Pull Request -> develop
        │
        ▼
┌─────────────────────────────┐
│ Matrix: Go 1.17 / Go 1.18   │
│  1. Checkout do código      │
│  2. Setup do Go             │
│  3. go test                 │
│  4. go run math.go          │
│  5. Setup QEMU + Buildx     │
│  6. Login no Docker Hub     │
│  7. Build & push da imagem  │
└─────────────────────────────┘
```

A definição completa está em [.github/workflows/ci.yml](.github/workflows/ci.yml).

## Estrutura

```
.
├── .github/workflows/ci.yml   # Pipeline do GitHub Actions
├── Dockerfile                 # Imagem da aplicação (golang:1.18)
├── go.mod
├── math.go                    # Função Sum e ponto de entrada
└── math_test.go               # Teste unitário
```

## Como executar localmente

### Pré-requisitos

- [Go 1.17+](https://go.dev/dl/)
- [Docker](https://docs.docker.com/get-docker/) (opcional, para rodar em container)

### Com Go

```bash
git clone https://github.com/JoaoLucasXavier/golang-ci-sample.git
cd golang-ci-sample

# Rodar os testes
go test -v

# Executar a aplicação (imprime 3)
go run math.go
```

### Com Docker

```bash
docker build -t golang-ci-sample .
docker run --rm golang-ci-sample
```

## Configurando a pipeline no seu fork

1. Faça um fork do repositório.
2. Em **Settings > Secrets and variables > Actions**, crie os secrets:
   - `DOCKERHUB_USERNAME`: seu usuário do Docker Hub.
   - `DOCKERHUB_TOKEN`: um [Access Token](https://docs.docker.com/security/for-developers/access-tokens/) do Docker Hub.
3. Altere a tag da imagem em `ci.yml` (`tags:`) para `seu-usuario/nome-da-imagem:latest`.
4. Abra um Pull Request para a branch `develop` e acompanhe a execução na aba **Actions**.

## Tecnologias

- Go
- GitHub Actions
- Docker / Docker Buildx / QEMU
- Docker Hub

## Autor

**João Lucas Xavier Gonçalves**, Desenvolvedor Full Stack

[LinkedIn](https://www.linkedin.com/in/joaolucasxaviergoncalves/) · [GitHub](https://github.com/JoaoLucasXavier)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
