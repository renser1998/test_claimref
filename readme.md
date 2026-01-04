# 🧪 Тестирование восстановления PV для StatefulSet

Этот стенд предназначен для **практического тестирования сценария восстановления PersistentVolume (PV)**, созданного через StorageClass, и повторного подключения его к StatefulSet **после ручного удаления ресурсов**.

> ⚠️ В тесте **сначала удаляется StatefulSet**, иначе PVC не даст себя удалить.

---

## 🎯 Цель теста

Проверить, что:

* StatefulSet использует **существующий PVC**, если он уже есть
* PV с `reclaimPolicy: Retain` **сохраняет данные** после удаления PVC
* PV можно вручную привязать обратно через восстановленный PVC

---

## 🧱 Архитектура стенда

* StorageClass: `test-retain-sc` (`Retain`)
* PersistentVolume: `test-pv-0`
* StatefulSet: `test-sts` (1 replica)
* VolumeClaimTemplate: `data`
* Контейнер: `busybox`

---

## 1️⃣ StorageClass

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: test-retain-sc
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
reclaimPolicy: Retain
```

---

## 2️⃣ PersistentVolume

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: test-pv-0
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  storageClassName: test-retain-sc
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: /tmp/k8s-test-pv-0
```

---

## 3️⃣ StatefulSet

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: test-sts
spec:
  serviceName: "test-sts"
  replicas: 1
  selector:
    matchLabels:
      app: test-sts
  template:
    metadata:
      labels:
        app: test-sts
    spec:
      containers:
        - name: app
          image: busybox
          command:
            - sh
            - -c
            - |
              echo "started at $(date)" >> /data/log.txt
              while true; do
                date >> /data/log.txt
                sleep 5
              done
          volumeMounts:
            - name: data
              mountPath: /data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes:
          - ReadWriteOnce
        storageClassName: test-retain-sc
        resources:
          requests:
            storage: 1Gi
```

---

## 4️⃣ Проверка начального состояния

Ожидаемо:

* Pod: `test-sts-0`
* PVC: `data-test-sts-0`
* PV: `test-pv-0 (Bound)`

---

## 5️⃣ Проверка записи данных

```bash
kubectl exec -it test-sts-0 -- tail -f /data/log.txt
```

---

# 🔥 Основной сценарий тестирования

## 6️⃣ Удаляем StatefulSet

```bash
kubectl delete statefulset test-sts
```

> PVC **останется**, но больше не будет защищён контроллером StatefulSet

---

## 7️⃣ Удаляем PVC вручную

```bash
kubectl delete pvc data-test-sts-0
```

Проверяем PV:

```bash
kubectl get pv
```

Состояние:

```
STATUS: Released
```

---

## 8️⃣ Освобождаем PV (удаляем claimRef)

```bash
kubectl edit pv test-pv-0
```

Удалить блок:

```yaml
claimRef:
```

После этого:

```bash
kubectl get pv
```

```
STATUS: Available
```

---

## 9️⃣ Восстанавливаем PVC вручную

⚠️ Имя **обязано совпадать** с ожидаемым StatefulSet

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-test-sts-0
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: test-retain-sc
  volumeName: test-pv-0
  resources:
    requests:
      storage: 1Gi
```

```bash
kubectl apply -f pvc-restore.yaml
```

---

## 🔁 10️⃣ Восстанавливаем StatefulSet

```bash
kubectl apply -f statefulset.yaml
```

Kubernetes:

* увидит существующий PVC
* **не создаст новый**
* подключит старый PV

---

## 11️⃣ Проверяем сохранность данных

```bash
kubectl exec -it test-sts-0 -- tail /data/log.txt
```