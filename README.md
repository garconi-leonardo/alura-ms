# Microsserviços na prática

Ambiente usado no curso *Microsserviços na prática: entendendo a tomada de decisões*, da Alura. O código de cada serviço é do instrutor e fica em submódulos; este repositório reúne os serviços e sobe tudo com Docker Compose para estudar a comunicação entre eles.

## Serviços

| Serviço | Tecnologia | Papel |
|---|---|---|
| `front-end` | Angular | Interface web |
| `mkt-node` | Node.js | Marketing e captação de alunos |
| `financeiro-php` | PHP | Cobrança e matrículas pagas |
| `academico-php` | PHP (CLI) | Processamento acadêmico |
| `academico-php-web` | PHP | API acadêmica |
| `servicos-nginx` | Nginx | API Gateway |

## Como executar

```bash
git clone --recurse-submodules https://github.com/garconi-leonardo/alura-ms.git
cd alura-ms
docker compose up
```

Se o repositório já foi clonado sem os submódulos:

```bash
git submodule update --init --recursive
```

## O que estudei aqui

- Divisão de um sistema em serviços por contexto de negócio
- API Gateway com Nginx
- Comunicação síncrona (HTTP) e assíncrona (mensageria) entre serviços
- Serviços em linguagens diferentes no mesmo ambiente
