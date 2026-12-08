Respostas:

docker rm -f db: remove o container db, além de preservar os volumes e se for recriado o docker novamente, ele usará o volume existente e recuperará os dados

docker volume rm dados-db: remove o volume dados-db que o Docker gerencia, irá apagar os dados definitivamente e exigirá recriar tudo novamente.

____________________________________________________________________

docker rm -f api db adminer: remove todos os container juntos
docker network rm rede-api: remove a rede que conecta os containers
docker volume rm dados-db: remove o volume que guarda os dados das visitas

docker network create
docker volume create

docker run -d --name db --network rede-api -e POSTGRES_PASSWORD=senha123 -v dados-db:/var/lib/postgresql/data postgres:16

