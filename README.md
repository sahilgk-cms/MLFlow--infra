# MLFlow--infra

## How to run
- Login to the EC2 instance using ssh.
```
ssh <user>@<ec2-private-ip>
```
- Go the folder repo.
- Run docker compose to start the mlflow server on port:5000
```
docker-compose up -d build
```
