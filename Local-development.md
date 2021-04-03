This project needs a postgres instance and the buffalo cli installed.

Run the database server using docker

```bash
docker run --name trober-postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_USER=postgres -p 5432:5432 -d postgres
```

Once the pg service is running, create new databases

```bash
buffalo pop create -a
```

To run the application:

```bash
buffalo pop migrate
buffalo dev
```

## Profiling

```bash
go test -cpuprofile cpu.prof -memprofile mem.prof ./actions
```

## Mocking

Install mockgen

```bash
go get github.com/golang/mock/mockgen@v1.5.0
```

