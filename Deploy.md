Now, that local Docker Image is ready and all the secrets are in place, we can control the service using Docker CLI providing default docker-compose.yml configuration file located in the root of this repository.

```sh
docker stack deploy -c docker-compose.yml im-api
```