#  Documentación Técnica: Introducción a Kubernetes 

Esta documentación registra el progreso práctico, comandos ejecutados y conceptos aprendidos durante la primera sesión intensiva de Kubernetes (K8s).

---

##  1. Conceptos Fundamentales

En esta sesión se introdujeron los pilares de la orquestación de contenedores:

* **Clúster:** Un conjunto de nodos (máquinas de cómputo) gestionados por un componente central llamado *Control Plane*. En nuestro entorno local de desarrollo, utilizamos **Minikube** para simular un clúster completo de un solo nodo sobre Docker.
* **Pod:** La unidad mínima de ejecución en Kubernetes. Un Pod es una "envoltura" o abstracción que aloja uno o más contenedores (en nuestro caso, un contenedor corriendo Nginx basado en Alpine Linux), compartiendo la misma dirección IP, ciclo de vida y espacio de almacenamiento.
* **Deployment:** Un controlador de alto nivel que gestiona el ciclo de vida y el escalado de los Pods. En lugar de crear Pods efímeros de forma manual, el Deployment asegura que se mantenga un número específico de réplicas corriendo de forma idéntica, encargándose de la auto-reparación (*self-healing*) si alguna de ellas falla o se destruye.

---

##  2. Guía de Ejecución Paso a Paso

### Paso 1: Configuración de Herramientas en el Sistema Operativo
Para poder administrar e interactuar con el clúster local, se instalaron los binarios necesarios en la distribución Linux.

1.  **Instalación de `kubectl`** (La interfaz de línea de comandos estándar de Kubernetes):
    ```bash
    curl -LO "[https://dl.k8s.io/release/$](https://dl.k8s.io/release/$)(curl -L -s [https://dl.k8s.io/release/stable.txt](https://dl.k8s.io/release/stable.txt))/bin/linux/amd64/kubectl"
    sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
    ```
    *Comprobación de la instalación:* `kubectl version --client`

2.  **Instalación de Minikube** (Ecosistema local para levantar K8s en entornos de desarrollo):
    ```bash
    curl -LO [https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64](https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64)
    sudo install minikube-linux-amd64 /usr/local/bin/minikube
    ```

3.  **Inicialización del Clúster:**
    Se arrancó el entorno de Kubernetes indicándole que utilice Docker como el hipervisor/driver subyacente:
    ```bash
    minikube start --driver=docker
    ```

4.  **Verificación del Estado del Clúster:**
    ```bash
    kubectl get nodes
    ```
    *Salida confirmada:* Un nodo llamado `minikube` en estado `Ready`.

---

### Paso 2: Creación del Directorio de Trabajo y Manifiesto del Pod
Se creó un entorno limpio en la ruta local `~/Escritorio/primer-pod` y se abrió la carpeta con Visual Studio Code.

1.  Se definió la configuración del primer Pod individual dentro del archivo estructurado **`primer-pod.yaml`**:
    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: mi-primer-pod
      labels:
        app: web
    spec:
      containers:
      - name: nginx-container
        image: nginx:alpine
        ports:
        - containerPort: 80
    ```

2.  **Despliegue del recurso en el clúster:**
    Utilizando la terminal integrada de VS Code, se aplicó el manifiesto al clúster activo:
    ```bash
    kubectl apply -f primer-pod.yaml
    ```
    *Confirmación del sistema:* `pod/mi-primer-pod created`

---

### Paso 3: Descarga Automática e Inyección del Contenedor
Una vez que el clúster recibió el archivo, se activó el flujo interno de creación que pudimos auditar en los eventos:

1.  **Asignación de Nodo:** El planificador central (`default-scheduler`) analizó el estado del clúster y le asignó el Pod al nodo `minikube`.
2.  **Descarga de la Imagen (Pulling):** Al no encontrar la imagen localmente, el agente de Kubernetes (`kubelet`) se conectó a internet (Docker Hub) y descargó la imagen oficial de `nginx:alpine` (un total de 62,296,371 bytes) en un tiempo récord de **3.951 segundos**.
3.  **Creación e Inicio:** Con la imagen ya descargada en el nodo, el sistema creó el contenedor de Docker e inició el proceso interno del servidor web de manera exitosa.

---

### Paso 4: Diagnóstico, Inspección y Logs de Recursos
Se practicaron los comandos de auditoría esenciales para verificar la salud interna del contenedor desplegado.

1.  **Verificación del estado de ejecución:**
    ```bash
    kubectl get pods
    ```
    *Salida registrada:* El Pod `mi-primer-pod` cambió su estado a `Running` satisfactoriamente.

2.  **Inspección profunda (Radiografía del Pod):**
    Para auditar la configuración interna y los eventos de red generados por el clúster, se ejecutó:
    ```bash
    kubectl describe pod mi-primer-pod
    ```
    *Métricas y datos clave observados en la salida:*
    * **Status:** `Running`
    * **IP Asignada:** `10.244.0.3` (Segmento de red virtual interno del clúster).

---

## 🔍 3. Diccionario Práctico de Comandos Esenciales

| Comando | Descripción Técnica |
| :--- | :--- |
| `kubectl apply -f [archivo.yaml]` | Envía y aplica la configuración del manifiesto al clúster (creación o actualización). |
| `kubectl get pods` | Lista todos los Pods en el namespace actual, indicando su estado de preparación y reinicios. |
| `kubectl describe pod [nombre]` | Extrae una auditoría técnica completa del Pod (direcciones IP, volúmenes, eventos y errores). |
| `kubectl logs [nombre]` | Recupera el flujo de salida estándar (stdout) y logs de acceso de la aplicación dentro del contenedor. |
| `kubectl delete pod [nombre]` | Remueve y destruye de forma inmediata y manual el Pod del clúster. |

---

##  4. Estado Actual del Proyecto y Próximo Hito

* **Estado:** El entorno local de **Minikube** está operativo y respondiendo comandos. El cliente `kubectl` está correctamente enlazado en la terminal integrada de VS Code. Hay un Pod individual de Nginx en ejecución estable tras descargarse su imagen en 3.9s.
* **Próximo Hito Práctico:** Reemplazar el archivo actual por un manifiesto del tipo `Deployment` para escalar la infraestructura a 3 réplicas simultáneas y realizar las pruebas de tolerancia a fallos (*self-healing*).

---

## Paso 5: Escalado a Alta Disponibilidad (Deployment)
Para evitar que la aplicación quede fuera de servicio si un contenedor falla, mutamos el archivo para crear un controlador de despliegue estable.

1. **Configuración del manifiesto (`primer-pod.yaml`):**
   Cambiamos el tipo a `Deployment` y definimos `replicas: 3`.

2. **Laboratorio de Tolerancia a Fallos (Self-Healing):**
   * Eliminamos un pod de forma manual con:  
     `kubectl delete pod [nombre-del-pod]`
   * **Resultado observado:** En menos de 5 segundos, Kubernetes detectó la baja y levantó un pod sustituto automático con un nombre aleatorio único, manteniendo la promesa de disponibilidad del clúster.

---

## Paso 6: Exposición de Servicios al Mundo Exterior (Service)
Los Pods están aislados en una red interna privada. Añadimos un objeto de tipo `Service` con la propiedad `NodePort` mapeando el puerto `30080`.

1. **Aplicación del Manifiesto Combinado:**
   ```bash
   kubectl apply -f primer-pod.yaml