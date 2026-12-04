# Projeto DevOps

Projeto acadêmico desenvolvido para aplicar conceitos e práticas da disciplina de **DevOps na prática**, incluindo integração contínua (CI), entrega contínua (CD), testes automatizados, conteinerização e infraestrutura como código (IaC).

## Sobre o projeto

O projeto consiste em uma aplicação para gerenciamento de séries, composta por um frontend desenvolvido com Next.js e uma API backend desenvolvida em Node.js com Express.

O objetivo é aplicar práticas de automação, qualidade e implantação de aplicações, utilizando ferramentas de integração contínua e entrega contínua, Docker e serviços da AWS.

## Tecnologias utilizadas

- **Frontend:** Next.js e React
- **Backend:** Node.js e Express
- **Testes:** Jest e Supertest
- **Conteinerização:** Docker e Docker Compose
- **Servidor web e proxy reverso:** Nginx
- **CI/CD:** GitHub Actions
- **Registro de imagens:** GitHub Container Registry (GHCR)
- **Cloud:** AWS (Amazon EC2)
- **Infraestrutura como código:** Terraform

## Estrutura do repositório

```text
projeto-devops/
├── .github/
│   └── workflows/
│       └── backend-ci.yml
├── backend/
├── frontend/
├── infrastructure/
│   └── terraform/
├── nginx/
├── scripts/
│   ├── deploy.bat
│   └── deploy.sh
├── docker-compose.yml
├── docker-compose.prod.yml
├── .gitignore
└── README.md
```
## **Integração contínua (CI)**

O projeto utiliza GitHub Actions para executar automaticamente os testes do backend em eventos de push e pull request direcionados à branch `main`.

O workflow realiza as seguintes etapas:

1. Checkout do código-fonte.
2. Configuração do ambiente Node.js.
3. Instalação das dependências.
4. Execução dos testes automatizados com Jest e Supertest.

Caso os testes sejam aprovados, o processo continua para a construção e publicação das imagens Docker.

## **Entrega contínua (CD)**

A etapa de entrega contínua é realizada automaticamente após a aprovação dos testes e a publicação das imagens.

O processo realiza as seguintes etapas:

1. Construção das imagens Docker do frontend e backend.
2. Publicação das imagens no GitHub Container Registry (GHCR).
3. Execução do deploy por meio de um runner self-hosted configurado na instância EC2.
4. Atualização dos containers utilizando Docker Compose.
5. Limpeza de imagens Docker antigas.

O deploy é executado automaticamente em pushes realizados na branch `main`.

## **Conteinerização e implantação**

A aplicação utiliza Docker para empacotar o frontend e o backend em containers independentes.

O Docker Compose é utilizado para orquestrar os serviços, enquanto o Nginx atua como proxy reverso, direcionando as requisições para o frontend e a API backend.

Na produção, a aplicação está hospedada em uma instância Amazon EC2, com os seguintes serviços:

- **Nginx:** recebe as requisições externas pela porta 80.
- **Frontend:** aplicação Next.js.
- **Backend:** API Node.js com Express.
- **Volume Docker:** mantém os dados das séries persistidos.

## **Scripts de deploy**

O projeto possui scripts para facilitar a execução local da aplicação:

- `scripts/deploy.sh`: execução em ambientes Linux.
- `scripts/deploy.bat`: execução em ambientes Windows.

Os scripts constroem as imagens e iniciam os containers utilizando Docker Compose.

## **Monitoramento e logs**

O acompanhamento da aplicação pode ser realizado por meio do histórico de execuções do GitHub Actions e dos comandos do Docker.

Para verificar o estado dos containers:

```bash
docker compose -f docker-compose.prod.yml ps
