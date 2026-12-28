# Домашнее задание к занятию «Helm»
Проверяем наличие Helm и устанавливаем его:
```
tankist@ubuntu:~/tankist-kubernetes$ helm version
Команда «helm» не найдена, но может быть установлена с помощью:
sudo snap install helm
tankist@ubuntu:~/tankist-kubernetes$ sudo snap install helm --classic
helm 4.3.3 from Snapcrafters✪ installed
tankist@ubuntu:~/tankist-kubernetes$ helm list -A
NAME                    NAMESPACE               REVISION        UPDATED                                 STATUS       CHART                            APP VERSION
kubernetes-dashboard    kubernetes-dashboard    1               2026-11-07 16:56:04.964197731 +0400 +04 deployed     kubernetes-dashboard-7.14.0
traefik                 ingress                 1               2026-11-07 16:55:48.643679401 +0400 +04 deployed     traefik-37.4.0                   v3.6.2
```
Создаём манифесты [чарта](project/my-web-app/Chart.yaml) и [значений переменных](project/my-web-app/values.yaml):
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-7/my-web-app$ nano Chart.yaml
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-7/my-web-app$ nano values.yaml
```
Далее создаём шаблоны [frontend](project/my-web-app/templates/frontend-deployment.yaml) и [backend](project/my-web-app/templates/backend-deployment.yaml):
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-7/my-web-app/templates$ nano frontend-deployment.yaml
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-7/my-web-app/templates$ nano backend-deployment.yaml
```
Создаём пространства имён и упаковываем приложение в [архив](project/my-web-app-0.1.0.tgz):
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-7$ helm lint ./my-web-app
==> Linting ./my-web-app
[INFO] Chart.yaml: icon is recommended
1 chart(s) linted, 0 chart(s) failed
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-7$ helm package ./my-web-app
Successfully packaged chart and saved it to: /home/tankist/tankist-kubernetes/tankist-kubernetes-hw-7/my-web-app-0.1.0.tgz
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-7$ kubectl create namespace app1
namespace/app1 created
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-7$ kubectl create namespace app2
namespace/app2 created
```
Запускаем приложения:
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-7$ helm install app-v1 ./my-web-app -n app1 --set versionLabel=v1 --set frontend.image.tag=1.25-alpine --set frontend.port=9101 --set backend.httpPort=11101 --set backend.httpsPort=11201
NAME: app-v1
LAST DEPLOYED: Mon Dec 28 08:03:51 2026
NAMESPACE: app1
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-7$ helm install app-v2 ./my-web-app -n app1 --set versionLabel=v2 --set frontend.image.tag=1.26-alpine --set frontend.port=9102 --set backend.httpPort=11102 --set backend.httpsPort=11202
NAME: app-v2
LAST DEPLOYED: Mon Dec 28 08:04:04 2026
NAMESPACE: app1
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-7$ helm install app-v3 ./my-web-app -n app2 --set versionLabel=v3 --set frontend.image.tag=1.27-alpine --set frontend.port=9103 --set backend.httpPort=11103 --set backend.httpsPort=11203
NAME: app-v3
LAST DEPLOYED: Mon Dec 28 08:20:08 2026
NAMESPACE: app2
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-7$ kubectl get deployments,pods -n app1 -o wide
NAME                              READY   UP-TO-DATE   AVAILABLE   AGE   CONTAINERS   IMAGES                           SELECTOR
deployment.apps/app-v1-backend    1/1     1            1           17m   backend      wbitt/network-multitool:latest   app=backend,release=app-v1
deployment.apps/app-v1-frontend   1/1     1            1           17m   frontend     nginx:1.25-alpine                app=frontend,release=app-v1
deployment.apps/app-v2-backend    1/1     1            1           17m   backend      wbitt/network-multitool:latest   app=backend,release=app-v2
deployment.apps/app-v2-frontend   1/1     1            1           17m   frontend     nginx:1.26-alpine                app=frontend,release=app-v2
NAME                                   READY   STATUS    RESTARTS   AGE   IP             NODE     NOMINATED NODE   READINESS GATES
pod/app-v1-backend-587865479c-hvgss    1/1     Running   0          17m   10.1.243.216   ubuntu   <none>           <none>
pod/app-v1-frontend-66c4c69b4d-z7vnw   1/1     Running   0          17m   10.1.243.206   ubuntu   <none>           <none>
pod/app-v2-backend-667dd5cc95-9wjjf    1/1     Running   0          17m   10.1.243.212   ubuntu   <none>           <none>
pod/app-v2-frontend-765c8fb4d9-pbnll   1/1     Running   0          17m   10.1.243.220   ubuntu   <none>           <none>
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-7$ kubectl get deployments,pods -n app2 -o wide
NAME                              READY   UP-TO-DATE   AVAILABLE   AGE     CONTAINERS   IMAGES                           SELECTOR
deployment.apps/app-v3-backend    1/1     1            1           3m31s   backend      wbitt/network-multitool:latest   app=backend,release=app-v3
deployment.apps/app-v3-frontend   1/1     1            1           3m31s   frontend     nginx:1.27-alpine                app=frontend,release=app-v3
NAME                                   READY   STATUS    RESTARTS   AGE     IP             NODE     NOMINATED NODE   READINESS GATES
pod/app-v3-backend-dfc897849-cw8sm     1/1     Running   0          3m30s   10.1.243.211   ubuntu   <none>           <none>
pod/app-v3-frontend-5c9fbfd4c8-qdv5l   1/1     Running   0          3m30s   10.1.243.213   ubuntu   <none>           <none>
```
Проверяем результат с внешнего узла:
```
tankist@zabbix-vm:~$ curl http://192.168.0.2:9101
<h1>Release: app-v1 | Version: v1 | Image: 1.25-alpine</h1>
tankist@zabbix-vm:~$ curl http://192.168.0.2:9102
<h1>Release: app-v2 | Version: v2 | Image: 1.26-alpine</h1>
tankist@zabbix-vm:~$ curl http://192.168.0.2:9103
<h1>Release: app-v3 | Version: v3 | Image: 1.27-alpine</h1>
```
Выводим список на виртуальной машине с Helm:
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-7$ helm list -A
NAME                    NAMESPACE               REVISION        UPDATED                                 STATUS       CHART                            APP VERSION
app-v1                  app1                    1               2026-12-28 08:03:51.050464642 +0400 +04 deployed     my-web-app-0.1.0                 1.0
app-v2                  app1                    1               2026-12-28 08:04:04.770571626 +0400 +04 deployed     my-web-app-0.1.0                 1.0
app-v3                  app2                    1               2026-12-28 08:20:08.884155819 +0400 +04 deployed     my-web-app-0.1.0                 1.0
kubernetes-dashboard    kubernetes-dashboard    1               2026-11-07 16:56:04.964197731 +0400 +04 deployed     kubernetes-dashboard-7.14.0
traefik                 ingress                 1               2026-11-07 16:55:48.643679401 +0400 +04 deployed     traefik-37.4.0
```
