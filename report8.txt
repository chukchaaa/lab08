# Лабораторная работа 08

## Тема
Изучение систем автоматизации развёртывания и управления приложениями на примере Docker.

## Ход выполнения

### 1. Подготовка репозитория

```bash
export GITHUB_USERNAME=chukchaaa
cd ${GITHUB_USERNAME}/workspace
source scripts/activate
git clone https://github.com/${GITHUB_USERNAME}/lab07 lab08
cd lab08
git submodule update --init
git remote remove origin
git remote add origin https://github.com/${GITHUB_USERNAME}/lab08
```

### 2. Создание Dockerfile
```bash

cat > Dockerfile <<EOF
FROM ubuntu:18.04
EOF

cat >> Dockerfile <<EOF

RUN apt update
RUN apt install -yy gcc g++ cmake
EOF

cat >> Dockerfile <<EOF

COPY . print/
WORKDIR print
EOF

cat >> Dockerfile <<EOF

RUN cmake -H. -B_build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=_install
RUN cmake --build _build
RUN cmake --build _build --target install
EOF

cat >> Dockerfile <<EOF

ENV LOG_PATH /home/logs/log.txt
EOF

cat >> Dockerfile <<EOF

VOLUME /home/logs
EOF

cat >> Dockerfile <<EOF

WORKDIR _install/bin
EOF

cat >> Dockerfile <<EOF

ENTRYPOINT ./demo
EOF
```

### 3. Сборка Docker-образа
```bash

docker build -t logger .

[+] Building 126.8s (14/14) FINISHED                             docker:default
 => [internal] load build definition from Dockerfile                       0.0s
 => => transferring dockerfile: 379B                                       0.0s
 => [internal] load metadata for docker.io/library/ubuntu:18.04            2.6s
 => [internal] load .dockerignore                                          0.0s
 => => transferring context: 2B                                            0.0s
 => [1/9] FROM docker.io/library/ubuntu:18.04@sha256:152dc042452c496007f  26.0s
 => => resolve docker.io/library/ubuntu:18.04@sha256:152dc042452c496007f0  0.0s
 => => sha256:f9a80a55f492e823bf5d51f1bd5f87ea3eed1cb3178 2.30kB / 2.30kB  0.0s
 => => sha256:7c457f213c7634afb95a0fb2410a74b7b5bc0ba5 25.69MB / 25.69MB  23.2s
 => => sha256:152dc042452c496007f07ca9127571cb9c29697f42a 1.33kB / 1.33kB  0.0s
 => => sha256:dca176c9663a7ba4c1f0e710986f5a25e672842963d95b9 424B / 424B  0.0s
 => => extracting sha256:7c457f213c7634afb95a0fb2410a74b7b5bc0ba527033362  2.7s
 => [internal] load build context                                          0.1s
 => => transferring context: 3.53MB                                        0.1s
 => [2/9] RUN apt update                                                  22.4s
 => [3/9] RUN apt install -yy gcc g++ cmake                               63.3s 
 => [4/9] COPY . print/                                                    0.2s 
 => [5/9] WORKDIR print                                                    0.0s 
 => [6/9] RUN cmake -H. -B_build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTA  6.8s 
 => [7/9] RUN cmake --build _build                                         2.9s 
 => [8/9] RUN cmake --build _build --target install                        0.8s 
 => [9/9] WORKDIR _install/bin                                             0.2s 
 => exporting to image                                                     1.5s
 => => exporting layers                                                    1.4s
 => => writing image sha256:3f18ac5701b27b6a61f2662278f93d5b72b7ac96445c4  0.0s
 => => naming to docker.io/library/logger         
```
```bash

docker images
REPOSITORY   TAG       IMAGE ID       CREATED         SIZE
logger       latest    3f18ac5701b2   6 minutes ago   347MB
```
### 4. Запуск контейнера
```bash

mkdir logs
docker run -it -v "$(pwd)/logs/:/home/logs/" logger
```

Вводим несколько строк внутри контейнера.
### 5. Проверка логов
```bash

cat logs/log.txt
laba08
docker
example
```

### 6. Информация о контейнере
```bash

docker inspect logger


[
    {
        "Id": "sha256:3f18ac5701b27b6a61f2662278f93d5b72b7ac96445c4f2c7aff88a3976f0e15",
        "RepoTags": [
            "logger:latest"
        ],
        "RepoDigests": [],
        "Parent": "",
        "Comment": "buildkit.dockerfile.v0",
        "Created": "2026-05-21T00:16:04.277529054+03:00",
        "DockerVersion": "",
        "Author": "",
        "Config": {
            "Hostname": "",
            "Domainname": "",
            "User": "",
            "AttachStdin": false,
            "AttachStdout": false,
            "AttachStderr": false,
            "Tty": false,
            "OpenStdin": false,
            "StdinOnce": false,
            "Env": [
                "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "LOG_PATH=/home/logs/log.txt"
            ],
            "Cmd": null,
            "Image": "",
            "Volumes": {
                "/home/logs": {}
            },
            "WorkingDir": "/print/_install/bin",
            "Entrypoint": [
                "/bin/sh",
                "-c",
                "./demo"
            ],
            "OnBuild": null,
            "Labels": {
                "org.opencontainers.image.ref.name": "ubuntu",
                "org.opencontainers.image.version": "18.04"
            }
        },
        "Architecture": "amd64",
        "Os": "linux",
        "Size": 346896194,
        "GraphDriver": {
            "Data": {
                "LowerDir": "/var/lib/docker/overlay2/2j13brc3w282e6i1a2x54zev2/diff:/var/lib/docker/overlay2/tigqs4g878ymixl4nfaxeetor/diff:/var/lib/docker/overlay2/yml6yare9zb6090pooscknydr/diff:/var/lib/docker/overlay2/cpfgoor9546xmwgbtwtxdzbup/diff:/var/lib/docker/overlay2/iwlobneyha17mtckotr02n55o/diff:/var/lib/docker/overlay2/p5or8vq2h296xrg355znrxxut/diff:/var/lib/docker/overlay2/zsnwpzcf90m210p8dbc8617pl/diff:/var/lib/docker/overlay2/bc91e7a6f8380402704959c6a0397e14f62b5fd85b955b58376cfcfbf950e80b/diff",
                "MergedDir": "/var/lib/docker/overlay2/itw8jncx78h8s2v44wagbl5cs/merged",
                "UpperDir": "/var/lib/docker/overlay2/itw8jncx78h8s2v44wagbl5cs/diff",
                "WorkDir": "/var/lib/docker/overlay2/itw8jncx78h8s2v44wagbl5cs/work"
            },
            "Name": "overlay2"
        },
        "RootFS": {
            "Type": "layers",
            "Layers": [
                "sha256:548a79621a426b4eb077c926eabac5a8620c454fb230640253e1b44dc7dd7562",
                "sha256:10f97eba8c3800d32499f251dbf2049ce11b6135b39665cfba73e774bc021b52",
                "sha256:428e0d61a6847e4cd96eddc608d5ce8062eede48cf3343fbaff53cc73e193248",
                "sha256:56e295a3eb059e693679857f4c02f01ca769df702ef0d4d9d4472b43247c0f15",
                "sha256:5f70bf18a086007016e948b04aed3b82103a36bea41755b6cddfaf10ace3c6ef",
                "sha256:52f105e21cdbbdd3c5531a441b3fd4af34e700ce3ac8727433e01218cbaa07e4",
                "sha256:f6a5b9ef0d1797b082a7cf2ecf3d55fd425c635214541beaae8be7b1fb8945ac",
                "sha256:beeb67e79cbb72119664df8af25ef2b65735d8f90a08f5ea881af7ad4d79a9bf",
                "sha256:5f70bf18a086007016e948b04aed3b82103a36bea41755b6cddfaf10ace3c6ef"
            ]
        },
        "Metadata": {
            "LastTagTime": "2026-05-21T00:16:05.742595356+03:00"
        }
    }
]
```

### Настройка CI
```bash

mkdir -p .github/workflows
cat > .github/workflows/docker.yml << 'EOF'
name: Docker CI

on:
  push:
    branches: [ main, master ]
  pull_request:
    branches: [ main, master ]

jobs:
  docker:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Build Docker image
      run: docker build -t logger .
    
    - name: Run container and test
      run: |
        mkdir logs
        echo -e "test1\ntest2\ntest3" | docker run -i -v "$(pwd)/logs/:/home/logs/" logger
        cat logs/log.txt
    
    - name: Check logs
      run: |
        grep "test1" logs/log.txt
        grep "test2" logs/log.txt
        grep "test3" logs/log.txt
EOF
```




