# k8s
# Экзамен Kubernetes - Развертывание веб-приложения

## 📋 Описание проекта

Данный проект представляет собой развертывание простого веб-приложения на базе образа `nginx:1.27-alpine` в кластере Kubernetes. Приложение использует `ConfigMap` для хранения HTML-страницы, что позволяет изменять содержимое без пересборки Docker-образа.

## 🏗️ Архитектура

Проект использует следующие ресурсы Kubernetes:

| Ресурс | Имя | Описание |
|--------|-----|----------|
| **Namespace** | `exam-k8s` | Изолирует приложение от остального кластера |
| **ConfigMap** | `exam-web-config` | Хранит файл `index.html` внешне |
| **Deployment** | `exam-web` | Управляет 2 репликами приложения |
| **Service** | `exam-web-service` | Открывает доступ к приложению внутри кластера (ClusterIP) |

## 🔧 Предварительные требования

Перед развертыванием приложения убедитесь, что у вас установлено:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) с включенным Kubernetes
- [kubectl](https://kubernetes.io/ru/docs/tasks/tools/) установлен и настроен
- Работающий кластер Kubernetes

### Проверка предварительных требований

```bash
# Проверить kubectl
kubectl version --client

# Проверить узлы кластера
kubectl get nodes
```
🚀 Развертывание
1. Применить манифесты
```bash
kubectl apply -f exam-k8s.yaml
```
2. Проверить состояние ресурсов
```bash
# Показать все объекты в namespace
kubectl get all -n exam-k8s

# Показать поды подробно
kubectl get pods -n exam-k8s
```
3. Проверить работу приложения
Открыть туннель к сервису:

```bash
kubectl -n exam-k8s port-forward service/exam-web-service 8080:8080
```
В другом терминале:
```bash
curl http://localhost:8080
```
Или открыть в браузере: http://localhost:8080

<img width="960" height="512" alt="exam2" src="https://github.com/user-attachments/assets/6afc25af-e468-4cc5-9ceb-2fc7565fca96" />

