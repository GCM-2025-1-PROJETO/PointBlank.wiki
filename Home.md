# PointBlank

**PointBlank** é um sistema desenvolvido como parte da disciplina **DIM0517 - Gerência de Configuração e Mudanças - T01 (2025.1)** do curso de **Tecnologia da Informação** no **Instituto Metrópole Digital (IMD)** da **Universidade Federal do Rio Grande do Norte (UFRN)**.

## 👨‍💻 Equipe de Desenvolvimento

- **Pablo Deyvid de Paiva** - [pablodeyvid11](https://github.com/pablodeyvid11)
- **Gabriel Carvalho Pereira Silva** - [gabrieloak123](https://github.com/gabrieloak123)
- **Joao Victor Goncalves de Albuquerque Saraiva** - [saraivajv](https://github.com/saraivajv)

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Kotlin
- **Framework:** Spring Boot
- **Build Tool:** Maven
- **Controle de Versão:** Git + GitHub

## 💻 Configuração do Ambiente de Execução

Esta seção descreve os passos necessários para configurar e executar o sistema **PointBlank** localmente utilizando Docker. O processo consiste em baixar a imagem da aplicação a partir do GitHub Container Registry e iniciar um container.

### Pré-requisitos

- **Docker:** É essencial ter o Docker instalado e em execução na sua máquina. Para instruções de instalação, consulte a [documentação oficial do Docker](https://docs.docker.com/engine/install/).

---

### 🚀 Executando a Aplicação

Siga os passos abaixo para ter a aplicação rodando em seu ambiente.

#### 1. Baixar a Imagem do Docker

Abra seu terminal ou prompt de comando e execute o seguinte comando para baixar (pull) a imagem da aplicação a partir do GitHub Container Registry.

> **Nota:** Substitua `rel-3.1` pela tag da versão específica que você deseja executar, caso seja diferente.

```bash
docker pull ghcr.io/gcm-2025-1-projeto/pointblank:rel-3.1
```

#### 2. Iniciar o Container

Após o download da imagem ser concluído, utilize o comando abaixo para iniciar um container a partir dela.

```bash
docker run -d -p 8080:8080 --name pointblank-api ghcr.io/gcm-2025-1-projeto/pointblank:rel-3.1
```

**Análise do comando:**

-   `docker run`: Inicia um novo container.
-   `-d` (detached): Executa o container em segundo plano, liberando seu terminal.
-   `-p 8080:8080`: Mapeia a porta 8080 do seu computador (host) para a porta 8080 do container, onde a aplicação está exposta.
-   `--name pointblank-api`: Define um nome amigável para o container, facilitando sua identificação e gerenciamento.
-   `ghcr.io/...`: O nome e a tag da imagem que será utilizada para criar o container.

#### 3. Verificar a Execução

Para confirmar que o container está em execução, você pode listar os containers ativos com o comando:

```bash
docker ps
```

Você deverá ver uma saída similar a esta, mostrando o container `pointblank-api` em execução:

```
CONTAINER ID   IMAGE                                                 COMMAND                  CREATED          STATUS          PORTS                    NAMES
a1b2c3d4e5f6   ghcr.io/gcm-2025-1-projeto/pointblank:rel-3.1   "java -jar applicati…"   15 seconds ago   Up 14 seconds   0.0.0.0:8080->8080/tcp   pointblank-api
```

#### 4. Acessando a API

Com o container em execução, a API do sistema PointBlank estará acessível em seu navegador ou através de ferramentas de API (como Postman ou Insomnia) no seguinte endereço:

`http://localhost:8080`

Você pode conferir a nossa documentação em: [API DOCS](https://github.com/GCM-2025-1-PROJETO/PointBlank/wiki/API-Docs)

---

> Este projeto tem caráter acadêmico e visa aplicar os conceitos de controle de versão, automação e processos de mudanças no ciclo de vida de software.
