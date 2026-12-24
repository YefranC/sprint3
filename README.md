# Availability on AWS with Kong and a second database

Infrastructure and load test for an availability requirement: notice that the service failed and alert the operator. Terraform creates the machines, Kong acts as the circuit breaker, and a status page shows whether the service answers.

Third sprint of the Software Architecture course (ISIS-2503) at Universidad de los Andes, November 2025.

## How it works

```mermaid
flowchart LR
    J["JMeter, 80 users"] --> K["Kong :8000, circuit breaker"]
    M["Status page, every 3 s"] --> K
    K --> S["Django server :8080"]
    S --> A[("PostgreSQL A")]
    S -. "spare" .-> B[("PostgreSQL B")]
```

- **Kong** sits in front of the application. With its health checks on, it stops sending traffic to a server that no longer answers.
- **Two PostgreSQL instances** give the application a second database to switch to. The server starts on instance A.
- **The status page** asks for `/alarms/` every three seconds. It turns red if the request fails, takes more than three seconds, or Kong reports that no server is available.

## What is in this repository

- **`deployment.tf`**: four security groups and four EC2 instances. Its scripts install PostgreSQL and prepare the Django application.
- **`disponibilidad.jmx`**: JMeter plan with 80 concurrent users that request `/alarms/` through Kong until you stop it.
- **`provesi.html`**: the status page. The inventory numbers on it are sample data.

The Django application is the course's sample one, [ISIS2503-MonitoringApp](https://github.com/ISIS2503/ISIS2503-MonitoringApp/tree/Circuit-Breaker), branch `Circuit-Breaker`.

## Run it

1. Create the machines with `terraform init` and `terraform apply`. You need AWS credentials.
2. On the Kong instance, install Kong, turn on its health checks and point it to the server's private IP, which you get with `terraform output provesi_servidor_private_ip`. The sample application includes a `kong.yml` to start from. The instances have no key pair, so connect with EC2 Instance Connect.
3. On the server, start Django with `python3 manage.py runserver 0.0.0.0:8080`.
4. Get the new address with `terraform output kong_public_ip`. Use it to replace the old one in `provesi.html` (`KONG_IP`) and in `disponibilidad.jmx`.
5. Open the status page and start the JMeter plan. Stop the server to see the alert.

Remove everything with `terraform destroy`.

## Limits

- Switching to database B is not automated. The server has to be pointed at it.
- PostgreSQL accepts connections without a password, and the security groups open its port to any address. That is only acceptable in a lab that you destroy afterwards.
