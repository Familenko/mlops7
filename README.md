# MLOps7 - GitOps деплой через ArgoCD

Цей репозиторій містить Terraform-конфігурацію для встановлення ArgoCD в EKS та GitOps-маніфести для деплою MLflow через ArgoCD.

## Структура проєкту

- `argocd/` - Terraform-конфігурація для встановлення ArgoCD через Helm
- `argocd/values/argocd-values.yaml` - Helm values для ArgoCD
- `namespaces/infra-tools/ns.yaml` - маніфест namespace для інфраструктурних інструментів
- `namespaces/application/ns.yaml` - цільовий namespace для застосунку
- `namespaces/application/application.yaml` - ArgoCD Application для Helm-деплою MLflow

## 1) Запуск Terraform (init/apply)

```bash
cd argocd
terraform init
terraform plan
terraform apply -auto-approve
```

## 2) Перевірка, що ArgoCD працює

```bash
kubectl get pods -n infra-tools
kubectl get svc -n infra-tools
```

Очікуваний результат: у namespace infra-tools працюють кілька pod-ів з префіксом `argocd-`.

## 3) Відкриття ArgoCD UI та вхід

Зробіть port-forward для ArgoCD API server:

```bash
kubectl -n infra-tools port-forward svc/argocd-server 8080:443
```

Відкрийте UI:

- http://localhost:8080

Отримайте початковий пароль admin:

```bash
kubectl -n infra-tools get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 --decode; echo
```

Дані для входу:

- Логін: `admin`
- Пароль: вивід команди вище

## 4) Перевірка Application та синхронізації деплою

Перевірте об'єкт ArgoCD Application:

```bash
kubectl get applications -n infra-tools
kubectl describe application mlflow -n infra-tools
```

Перевірте, що ресурси створені в цільовому namespace:

```bash
kubectl get all -n application
kubectl get pods -n application
```

## 5) Доступ до сервісу MLflow

Знайдіть створений сервіс:

```bash
kubectl get svc -n application
```

Port-forward (приклад, якщо ім'я сервісу `mlflow`):

```bash
kubectl -n application port-forward svc/mlflow 5000:5000
```

Після цього відкрийте:

- http://localhost:5000

## Посилання на Application маніфест

- Репозиторій: https://github.com/Familenko/mlops7

## Очищення ресурсів, щоб уникнути витрат

```bash
cd argocd
terraform destroy -auto-approve
```
