# Домашнее задание к занятию «Как работает сеть в K8s»

-----

### Задание 1. Создать сетевую политику или несколько политик для обеспечения доступа

1. Создать deployment'ы приложений frontend, backend и cache и соответсвующие сервисы.
2. В качестве образа использовать network-multitool.
3. Разместить поды в namespace App.
4. Создать политики, чтобы обеспечить доступ frontend -> backend -> cache. Другие виды подключений должны быть запрещены.
5. Продемонстрировать, что трафик разрешён и запрещён.

### Решение 1. Создать сетевую политику или несколько политик для обеспечения доступа

#### Описание
Реализована сетевая сегментация:
frontend → backend → cache

#### Namespace

![SCR-1](https://github.com/vladrabbit/K8S-8/blob/main/SCR/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-02-08%20%D0%B2%2014.24.17.png)

#### Deployment и Service

 - frontend.yaml

    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
    name: frontend
    namespace: app
    spec:
    replicas: 1
    selector:
        matchLabels:
        app: frontend
    template:
        metadata:
        labels:
            app: frontend
        spec:
        containers:
            - name: frontend
            image: wbitt/network-multitool
            ports:
                - containerPort: 80

    ```
- backend.yaml

    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
    name: backend
    namespace: app
    spec:
    replicas: 1
    selector:
        matchLabels:
        app: backend
    template:
        metadata:
        labels:
            app: backend
        spec:
        containers:
            - name: backend
            image: wbitt/network-multitool
            ports:
                - containerPort: 80
    ```

- cache.yaml

    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
    name: cache
    namespace: app
    spec:
    replicas: 1
    selector:
        matchLabels:
        app: cache
    template:
        metadata:
        labels:
            app: cache
        spec:
        containers:
            - name: cache
            image: wbitt/network-multitool
            ports:
                - containerPort: 80
    ```

- frontend-svc.yaml

    ```yaml
    apiVersion: v1
    kind: Service
    metadata:
    name: frontend
    namespace: app
    spec:
    selector:
        app: frontend
    ports:
        - port: 80

    ```

- backend-svc.yaml

    ```yaml
    apiVersion: v1
    kind: Service
    metadata:
    name: backend
    namespace: app
    spec:
    selector:
        app: backend
    ports:
        - port: 80

    ```

- cache-svc.yaml

    ```yaml
    apiVersion: v1
    kind: Service
    metadata:
    name: cache
    namespace: app
    spec:
    selector:
        app: cache
    ports:
        - port: 80

    ```

#### Деплой мфнифестов и проверка

![SCR-2](https://github.com/vladrabbit/K8S-8/blob/main/SCR/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-02-08%20%D0%B2%2014.28.50.png)

![SCR-3](https://github.com/vladrabbit/K8S-8/blob/main/SCR/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-02-08%20%D0%B2%2014.33.46.png)

#### Проверка доступа без политик

![SCR-4](https://github.com/vladrabbit/K8S-8/blob/main/SCR/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-02-08%20%D0%B2%2014.35.59.png)

## NetworkPolicy

- default-deny.yaml

    ```yaml
    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata:
    name: default-deny
    namespace: app
    spec:
    podSelector: {}
    policyTypes:
        - Ingress

    ```

- allow frontend → backend (allow-frontend-backend.yaml)

    ```yaml
    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata:
    name: allow-frontend-to-backend
    namespace: app
    spec:
    podSelector:
        matchLabels:
        app: backend
    policyTypes:
        - Ingress
    ingress:
        - from:
            - podSelector:
                matchLabels:
                app: frontend
        ports:
            - protocol: TCP
            port: 80

    ```
- allow backend → cache (allow-backend-cache.yaml)

    ```yaml
    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata:
    name: allow-backend-to-cache
    namespace: app
    spec:
    podSelector:
        matchLabels:
        app: cache
    policyTypes:
        - Ingress
    ingress:
        - from:
            - podSelector:
                matchLabels:
                app: backend
        ports:
            - protocol: TCP
            port: 80

    ```


#### Проверка доступа после применения политик

![SCR-5](https://github.com/vladrabbit/K8S-8/blob/main/SCR/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-02-08%20%D0%B2%2014.44.28.png)

![SCR-6](https://github.com/vladrabbit/K8S-8/blob/main/SCR/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-02-08%20%D0%B2%2014.56.09.png)