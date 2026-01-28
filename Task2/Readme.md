Запуск minikube и metrics-server
```bash
minikube start --addons=metrics-server
```

Создаем namespace
```bash
 kubectl apply -f .\namespace.yaml
```

Добавляем приложение scaletestapp
```bash
 kubectl apply -f .\scaletestapp.yaml
```

Перед этим следует добавить токен для github API

Добавляем HPA
```bash
 kubectl apply -f .\scaletestapp.yaml
```

Запускаем locust в текущей директории
```bash
locust
```

Настраиваем параметры тестирования locust


Тестируем

Пример добавления дополнительного Pod
![Пример добавления дополнительного Pod](./images/1.png)

Locust
![Пример добавления дополнительного Pod](./images/2.png)



Prometheus

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install prometheus-operator prometheus-community/kube-prometheus-stack 
helm install my-prometheus-adapter prometheus-community/prometheus-adapter
```

Манифест ServiceMonitor Prometheus
```bash
 kubectl apply -f .\prometheus.yaml
```

Настройка Prometheus Adapter
```bash
helm upgrade my-prometheus-adapter prometheus-community/prometheus-adapter -f .\values.yaml
```

Настройка HPA для масштабирования по RPS
```bash
 kubectl apply -f .\hpa_custom_metrics.yaml
```

Результаты

Показатели метрик Prometheus
![Показатели метрик Prometheus](./images/prom_1.png)

Targets
![Targets](./images/prom_2.png)

Locust
![Пример добавления дополнительного Pod](./images/locust_1.png)

Масштабирование Pods
![Пример добавления дополнительного Pod](./images/scaling.png)
