# Previous Issues

## t2.micro Freezing & Crashing

on t2.micro instance, after running aws s3 commands (most of the time) kswapd0 would use 99% CPU and crash/freeze the instance. had to stop and start the instance to be able to SSH back in.

this is because RAM ran out, and kswapd0 was working too hard to compensate.

on t4g.small, same thing was fine, everything ran perfect.

(notes below are before i figured out it was the out of memory issue above)

randomly, i ran "aws --version" on the EC2 instance, but the terminal hung.

terminal would not ctrl+C (took very long time to register)

then checked the live site and API calls were not responding.

had to reboot the instance.

after rebooting, checked docker logs. below is output

```
2024-06-13T04:35:04.654Z  INFO 1 --- [lacey-bees-book-inventory-api] [nio-8080-exec-2] c.n.l.aspect.LoggingAspect               : START REQUEST: BookCategoriesController.getBookCategories() with arguments: []
2024-06-13T04:40:03.421Z  WARN 1 --- [lacey-bees-book-inventory-api] [l-1 housekeeper] com.zaxxer.hikari.pool.HikariPool        : HikariPool-1 - Thread starvation or clock leap detected (housekeeper delta=45s722ms525µs689ns).
2024-06-13T04:42:51.988Z  WARN 1 --- [lacey-bees-book-inventory-api] [l-1 housekeeper] com.zaxxer.hikari.pool.HikariPool        : HikariPool-1 - Thread starvation or clock leap detected (housekeeper delta=6m1s772ms700µs210ns).
2024-06-13T04:42:55.843Z  INFO 1 --- [lacey-bees-book-inventory-api] [nio-8080-exec-5] c.n.l.aspect.LoggingAspect               : START REQUEST: BookCategoriesController.getBookCategories() with arguments: []
2024-06-13T04:43:25.497Z  WARN 1 --- [lacey-bees-book-inventory-api] [l-1 housekeeper] com.zaxxer.hikari.pool.HikariPool        : HikariPool-1 - Thread starvation or clock leap detected (housekeeper delta=45s176ms821µs356ns).
2024-06-13T04:45:25.907Z  WARN 1 --- [lacey-bees-book-inventory-api] [nio-8080-exec-2] com.zaxxer.hikari.pool.PoolBase          : HikariPool-1 - Failed to validate connection com.mysql.cj.jdbc.ConnectionImpl@72df6149 (No operations allowed after connection closed.). Possibly consider using a shorter maxLifetime value.
2024-06-13T04:45:27.376Z  WARN 1 --- [lacey-bees-book-inventory-api] [nio-8080-exec-2] o.h.engine.jdbc.spi.SqlExceptionHelper   : SQL Error: 0, SQLState: 08003
2024-06-13T04:45:27.402Z ERROR 1 --- [lacey-bees-book-inventory-api] [nio-8080-exec-2] o.h.engine.jdbc.spi.SqlExceptionHelper   : HikariPool-1 - Connection is not available, request timed out after 593365ms (total=9, active=1, idle=8, waiting=0)
2024-06-13T04:45:27.419Z ERROR 1 --- [lacey-bees-book-inventory-api] [nio-8080-exec-2] o.h.engine.jdbc.spi.SqlExceptionHelper   : No operations allowed after connection closed.
2024-06-13T04:45:30.294Z  INFO 1 --- [lacey-bees-book-inventory-api] [nio-8080-exec-5] c.n.l.aspect.LoggingAspect               : END REQUEST: BookCategoriesController.getBookCategories() with return value: [BookCategoryResponseDto(id=1, name=Fiction, totalBookCount=0, readBookCount=0, createdAt=2024-06-09T23:46:24Z, updatedAt=2024-06-09T23:46:24Z), BookCategoryResponseDto(id=2, name=Non-fiction, totalBookCount=0, readBookCount=0, createdAt=2024-06-09T23:46:24Z, updatedAt=2024-06-09T23:46:24Z), BookCategoryResponseDto(id=3, name=Classics, totalBookCount=0, readBookCount=0, createdAt=2024-06-09T23:46:24Z, updatedAt=2024-06-09T23:46:24Z), BookCategoryResponseDto(id=4, name=Cookbooks, totalBookCount=0, readBookCount=0, createdAt=2024-06-09T23:46:24Z, updatedAt=2024-06-09T23:46:24Z), BookCategoryResponseDto(id=5, name=Short Story Collections, totalBookCount=0, readBookCount=0, createdAt=2024-06-13T03:29:19.411914Z, updatedAt=2024-06-13T03:33:34.291997Z), BookCategoryResponseDto(id=6, name=Herbalism/Witchcraft, totalBookCount=0, readBookCount=0, createdAt=2024-06-13T03:29:42.004040Z, updatedAt=2024-06-13T03:29:42.004040Z), BookCategoryResponseDto(id=7, name=Mini Books, totalBookCount=0, readBookCount=0, createdAt=2024-06-13T03:33:46.194157Z, updatedAt=2024-06-13T03:33:46.194157Z)]
2024-06-13T04:45:31.172Z ERROR 1 --- [lacey-bees-book-inventory-api] [nio-8080-exec-2] c.n.l.aspect.LoggingAspect               : Exception in ListCrudRepository.findAll() :: org.springframework.transaction.CannotCreateTransactionException: Could not open JPA EntityManager for transaction
2024-06-13T04:45:31.178Z ERROR 1 --- [lacey-bees-book-inventory-api] [nio-8080-exec-2] c.n.l.aspect.LoggingAspect               : Exception in BookCategoriesServiceImpl.getBookCategories() :: org.springframework.transaction.CannotCreateTransactionException: Could not open JPA EntityManager for transaction
2024-06-13T04:45:31.178Z ERROR 1 --- [lacey-bees-book-inventory-api] [nio-8080-exec-2] c.n.l.aspect.LoggingAspect               : Exception in BookCategoriesController.getBookCategories() :: org.springframework.transaction.CannotCreateTransactionException: Could not open JPA EntityManager for transaction
2024-06-13T04:45:34.139Z  INFO 1 --- [lacey-bees-book-inventory-api] [ionShutdownHook] j.LocalContainerEntityManagerFactoryBean : Closing JPA EntityManagerFactory for persistence unit 'default'
2024-06-13T04:45:34.144Z  INFO 1 --- [lacey-bees-book-inventory-api] [ionShutdownHook] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Shutdown initiated...
2024-06-13T04:45:34.152Z  INFO 1 --- [lacey-bees-book-inventory-api] [ionShutdownHook] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Shutdown completed.
```

## Can't log in to AWS ECR from Windows

On Window laptop, got this error when trying to do the login step before building/pushing new image to ECR

```
nicke@legion:~/programming/projects/lacey-bees-book-inventory/backend
$ aws ecr-public get-login-password --region us-east-1 | docker login --username AWS --password-stdin public.ecr.aws/f0d1e9f6
Error saving credentials: error storing credentials - err: exit status 1, out: `error storing credentials - err: exit status 1, out: `The stub received bad data.``
```

### Workaround

Did this as a workaround 

```
nicke@legion:~/programming/projects/lacey-bees-book-inventory/backend
$ cd ~/.docker/
nicke@legion:~/.docker
$ echo '{"auths": {"https://index.docker.io/v1/": {}}, "HttpHeaders": { "User-Agent": "Docker-Client/19.03.12 (windows)"}}' > ~/.docker/config.json
nicke@legion:~/.docker
$ cd -
/c/Users/nicke/programming/projects/lacey-bees-book-inventory/backend
nicke@legion:~/programming/projects/lacey-bees-book-inventory/backend
$ aws ecr-public get-login-password --region us-east-1 | docker login --username AWS --password-stdin public.ecr.aws/f0d1e9f6
WARNING! Your password will be stored unencrypted in C:\Users\nicke\.docker\config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credential-stores

Login Succeeded
```

## Docker buildx command failing

After doing AWS ECR login, the command to create multi-architecture images failed, even after creating a docker builder.

### Root cause

The "default" builder was still being used, which uses the "docker" driver, which doesn't support multi-architecture. 

Had to set the builder being used to a new one using `docker buildx use <name>`. Check below terminal session.

NOTE: for some reason, `docker buildx use` wasn't switching to `mybuilder`. It switched to the `kind_joliot` random name builder though. Not sure why docker prevented using `mybuilder`.

```
nicke@legion:~/programming/projects/lacey-bees-book-inventory/backend
$ docker buildx ls
NAME/NODE           DRIVER/ENDPOINT                      STATUS    BUILDKIT   PLATFORMS
kind_joliot         docker-container
 \_ kind_joliot0     \_ desktop-linux                    running   v0.16.0    linux/amd64, linux/amd64/v2, linux/amd64/v3, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/386, linux/mips64le, linux/mips64, linux/arm/v7, linux/arm/v6
mybuilder           docker-container
 \_ mybuilder0       \_ npipe:////./pipe/docker_engine   running   v0.16.0    linux/amd64, linux/amd64/v2, linux/amd64/v3, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/386, linux/mips64le, linux/mips64, linux/arm/v7, linux/arm/v6
default*            docker
 \_ default          \_ default                          running   v0.15.2    linux/amd64, linux/amd64/v2, linux/amd64/v3, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/386, linux/mips64le, linux/mips64, linux/arm/v7, linux/arm/v6
desktop-linux       docker
 \_ desktop-linux    \_ desktop-linux                    running   v0.15.2    linux/amd64, linux/amd64/v2, linux/amd64/v3, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/386, linux/mips64le, linux/mips64, linux/arm/v7, linux/arm/v6
nicke@legion:~/programming/projects/lacey-bees-book-inventory/backend
$ docker buildx use mybuilder
nicke@legion:~/programming/projects/lacey-bees-book-inventory/backend
$ docker buildx ls
NAME/NODE           DRIVER/ENDPOINT                      STATUS    BUILDKIT   PLATFORMS
kind_joliot         docker-container
 \_ kind_joliot0     \_ desktop-linux                    running   v0.16.0    linux/amd64, linux/amd64/v2, linux/amd64/v3, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/386, linux/mips64le, linux/mips64, linux/arm/v7, linux/arm/v6
mybuilder           docker-container
 \_ mybuilder0       \_ npipe:////./pipe/docker_engine   running   v0.16.0    linux/amd64, linux/amd64/v2, linux/amd64/v3, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/386, linux/mips64le, linux/mips64, linux/arm/v7, linux/arm/v6
default*            docker
 \_ default          \_ default                          running   v0.15.2    linux/amd64, linux/amd64/v2, linux/amd64/v3, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/386, linux/mips64le, linux/mips64, linux/arm/v7, linux/arm/v6
desktop-linux       docker
 \_ desktop-linux    \_ desktop-linux                    running   v0.15.2    linux/amd64, linux/amd64/v2, linux/amd64/v3, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/386, linux/mips64le, linux/mips64, linux/arm/v7, linux/arm/v6
nicke@legion:~/programming/projects/lacey-bees-book-inventory/backend
$ docker buildx use kind_joliot
nicke@legion:~/programming/projects/lacey-bees-book-inventory/backend
$ docker buildx ls
NAME/NODE           DRIVER/ENDPOINT                      STATUS    BUILDKIT   PLATFORMS
kind_joliot*        docker-container
 \_ kind_joliot0     \_ desktop-linux                    running   v0.16.0    linux/amd64, linux/amd64/v2, linux/amd64/v3, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/386, linux/mips64le, linux/mips64, linux/arm/v7, linux/arm/v6
mybuilder           docker-container
 \_ mybuilder0       \_ npipe:////./pipe/docker_engine   running   v0.16.0    linux/amd64, linux/amd64/v2, linux/amd64/v3, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/386, linux/mips64le, linux/mips64, linux/arm/v7, linux/arm/v6
default             docker
 \_ default          \_ default                          running   v0.15.2    linux/amd64, linux/amd64/v2, linux/amd64/v3, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/386, linux/mips64le, linux/mips64, linux/arm/v7, linux/arm/v6
desktop-linux       docker
 \_ desktop-linux    \_ desktop-linux                    running   v0.15.2    linux/amd64, linux/amd64/v2, linux/amd64/v3, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/386, linux/mips64le, linux/mips64, linux/arm/v7, linux/arm/v6
nicke@legion:~/programming/projects/lacey-bees-book-inventory/backend
$ aws ecr-public get-login-password --region us-east-1 | docker login --username AWS --password-stdin public.ecr.aws/f0d1e9f6
WARNING! Your password will be stored unencrypted in C:\Users\nicke\.docker\config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credential-stores

Login Succeeded
nicke@legion:~/programming/projects/lacey-bees-book-inventory/backend
$ docker buildx build --platform linux/amd64,linux/arm64 -t public.ecr.aws/f0d1e9f6/lacey-bees-book-inventory-image-repo:latest --push .
```