# Kafka Server

Este proyecto levanta un entorno básico de Kafka con Zookeeper, Kafka y Kafdrop usando Docker Compose y también permite desplegar Kafdrop en Kubernetes.

## Requisitos

- Docker Desktop o Docker Engine
- Docker Compose v2
- kubectl configurado contra un cluster Kubernetes
- Opcional: un ingress controller en Kubernetes (por ejemplo, Traefik)

## Levantar con Docker Compose

1. Levanta los servicios:
   ```bash
   docker compose up -d
   ```

2. Verifica que los contenedores estén corriendo:
   ```bash
   docker compose ps
   ```

3. Para detener los servicios:
   ```bash
   docker compose down
   ```

## Levantar Kafdrop en Kubernetes

1. Aplica los manifiestos de Kubernetes:
   ```bash
   kubectl apply -f k8s/
   ```

2. Verifica que el deployment y el servicio estén listos:
   ```bash
   kubectl get pods,svc,ingress
   ```

3. Si estás usando un ingress local, añade la entrada al archivo hosts o usa el host configurado en el manifiesto. Por defecto se define:
   ```text
   kafdrop.local
   ```

4. Accede a Kafdrop desde el navegador:
   ```text
   http://kafdrop.local
   ```

## Enlaces útiles

- [Strimzi Quickstarts](https://strimzi.io/quickstarts/): guía oficial para desplegar Kafka en Kubernetes con Strimzi, ideal para entender la instalación, configuración y operación de clústeres de Kafka en entornos K8s. 
- [Video de referencia](https://www.youtube.com/watch?v=l4-wAvFYKCY&t=4524s): tutorial práctico en video que muestra un ejemplo de despliegue y uso de Kafka/Kubernetes, útil para complementar la documentación oficial.






