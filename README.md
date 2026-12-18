# Spring CRUD Master

A secured CRUD demo with a [React](https://react.dev/) frontend and a
[Spring Boot](https://spring.io/projects/spring-boot) /
[Spring Data REST](https://spring.io/projects/spring-data-rest) backend.

![Application screenshot](spring-react-crud-master/spring-react-crud-master/spring-react-crud-master/docs/img/spring-react-crud.png)

The application source is in
[`spring-react-crud-master/spring-react-crud-master/spring-react-crud-master/`](spring-react-crud-master/spring-react-crud-master/spring-react-crud-master/).
See its [local README](spring-react-crud-master/spring-react-crud-master/spring-react-crud-master/README.md)
for a short guide when working from that directory.

## Stack and prerequisites

- Java 17 (the version configured by the project)
- Spring Boot 3.1.3
- React 16, React Router 5, Bootstrap 5
- Node.js 18.14.2 and npm 9.5.0
- Maven Wrapper 3.9.0

The Maven build installs its configured Node.js and npm versions under `target/`.
No system Maven or Node.js installation is required when using the wrapper.

## Run locally

From the repository root:

```bash
cd spring-react-crud-master/spring-react-crud-master/spring-react-crud-master
./mvnw spring-boot:run
```

On Windows, run `mvnw.cmd spring-boot:run` from the project directory.
The application is available at <http://localhost:8080/>.

The database API is rooted at <http://localhost:8080/api/>. The default
Spring Data REST users endpoint is <http://localhost:8080/api/users>.

### Demo accounts

| Email | Password |
| --- | --- |
| `frodo@local` | `admin` |
| `gf@local` | `admin` |

These are demo credentials only. The initial users are created by
[`DatabaseLoader.java`](spring-react-crud-master/spring-react-crud-master/spring-react-crud-master/src/main/java/br/com/rodrigodev/app/user/DatabaseLoader.java)
when the database is empty. Do not use the demo credentials in a deployed
environment.

The default setup uses an embedded, in-memory H2 database; data is not
persistent across application restarts. PostgreSQL is not configured in this
checkout.

For HTTP Basic authentication, for example:

```bash
curl -u frodo@local:admin http://localhost:8080/api/users
```

## Development commands

Run these commands from the project directory:

```bash
./mvnw -DskipTests compile
./mvnw test
./mvnw package
```

The packaged application can be started with:

```bash
java -jar target/app-0.0.1-SNAPSHOT.jar
```

To rebuild frontend assets when JavaScript or CSS changes, run
`target/node/npm run watch` from the project directory. If Node.js and npm
are already on your `PATH`, `npm run watch` also works.

## Project layout

- Backend: `src/main/java/br/com/rodrigodev/app/`
- Frontend: `src/main/js/`
- Application configuration and web resources: `src/main/resources/`
- Tests: `src/test/java/`

`./mvnw test` currently runs one placeholder test. It does not yet verify
application startup or CRUD behavior. This repository does not currently
include a GitHub Actions workflow.

## Credits and license

This project was inspired by the
[Spring React and Spring Data REST tutorial](https://spring.io/guides/tutorials/react-and-spring-data-rest)
and the original [`mrsarm/spring-react-crud`](https://github.com/mrsarm/spring-react-crud)
project. The project is licensed under Apache-2.0.
