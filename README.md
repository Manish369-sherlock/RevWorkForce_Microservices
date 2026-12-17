# RevWorkForce Microservices

**An Angular HR portal backed by six Spring Boot services.** A gateway routes each request to a registered service. The Docker Compose stack includes Eureka, a configuration server and a shared MySQL database.

**Spring Cloud Gateway · Eureka · Spring Cloud Config · Angular · Docker Compose**

## Trace a request

When an employee applies for leave, the portal sends `POST /api/employees/leaves/apply`. The [gateway routes](api-gateway/src/main/java/com/revworkforce/apigateway/config/RouteConfig.java) match the employee leave path and use the service ID `LEAVE-SERVICE`. The [leave controller](leave-service/src/main/java/com/revworkforce/leaveservice/controller/EmployeeLeaveController.java) passes the request to the [leave service](leave-service/src/main/java/com/revworkforce/leaveservice/service/LeaveService.java).

This is a useful route to trace because both the employee management and leave modules contain a `LeaveService`. The gateway mapping identifies which application receives the HTTP request.

## Service map

| Domain | Compose port | Responsibilities |
| --- | ---: | --- |
| [Users](user-service) | 8081 | Authentication and user accounts |
| [Leave](leave-service) | 8082 | Leave requests, balances, attendance and holidays |
| [Performance](performance-service) | 8083 | Goals and reviews |
| [Employee management](employee-management-service) | 8084 | Staff records, expenses, chat and [invoice parsing](employee-management-service/src/main/java/com/revworkforce/employeemanagementservice/service/InvoiceParserService.java) |
| [Reporting](reporting-service) | 8085 | HR reports |
| [Notifications](notification-service) | 8086 | Notification delivery |

The services run as separate processes but use the same `workforce` schema in [Docker Compose](docker-compose.yml). Coordinate schema changes across consumers.

## Run the stack locally

Use Docker with the Compose plugin. Check that ports `3306`, `4200`, `8080–8086`, `8761` and `8888` are free.

1. Review local database, signing and mail settings before starting. Use disposable credentials and test data. Compose mounts [config-repo-docker](config-repo-docker) into the [configuration server](config-server). The separate [config-repo](config-repo) holds non-container settings.
2. From the repository root, validate the Compose file and start the stack.

```sh
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

3. Inspect Eureka at `http://localhost:8761`. Once the services register, open the [Angular portal](HRMS-Portal) at `http://localhost:4200`. The API gateway listens on `8080` and the configuration server on `8888`.

Invoice extraction expects Ollama on the host at `host.docker.internal:11434`. Check host resolution and model availability before testing that integration.

## Diagnose a failed request

| Symptom | First check |
| --- | --- |
| A service is absent from Eureka | Inspect the service logs and its configuration server connection. |
| A leave request fails at the gateway | Compare the request path with `RouteConfig` and the registered service ID. |
| The portal loads but data is missing | Check gateway responses, authentication and MySQL initialization in that order. |

```sh
docker compose logs --tail=80 api-gateway leave-service
docker compose down
```

For the version with a single Spring Boot backend, see [RevWorkForce HRMS](https://github.com/Manish369-sherlock/RevWorkForce-HRMS).

