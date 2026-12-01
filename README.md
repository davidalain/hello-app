# hello-app

Exemplo "Hello World" em Java 17 + Spring Boot da aula de contêineres com Docker.

- **Professor:** Prof. Dr. David Alain do Nascimento
- **Disciplina:** Tópicos Especiais em Sistemas Operacionais
- **Instituição:** Instituto Federal de Pernambuco (IFPE), Campus Paulista

## Obter o código

```bash
git clone https://github.com/davidalain/hello-app.git
cd hello-app
```

## Executar com Docker

```bash
docker build -t hello-app .
# -p <porta do host>:<porta do contêiner>
docker run -d -p 8080:8080 hello-app
curl http://localhost:8080
```

Resposta esperada:

```json
{"message":"Hello world"}
```

## Executar sem Docker (opcional)

Requer JDK 17 instalado.

```bash
./mvnw spring-boot:run
```

## Publicar no DockerHub

```bash
docker login
docker tag hello-app:latest <usuario>/meu-repositorio:latest
docker push <usuario>/meu-repositorio:latest
```

O arquivo `.github/workflows/docker-publish.yml` faz o mesmo pelo GitHub Actions,
usando os secrets `DOCKERHUB_USERNAME` e `DOCKERHUB_TOKEN`.
