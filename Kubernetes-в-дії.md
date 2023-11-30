## Адміністрування Kubernetes

1. Групи команд kubectl
Налаштування локального оточення та доступу до кластерів - основні завдання адміністрування Kubernetes. Інструментом імперативного підходу в Kubernetes є консольна утиліта `kubectl`, що має наступні групи команд:
```bash
Basic Commands: # базові 
  create          Create a resource from a file or from stdin
  expose          Take a replication controller, service, deployment or pod and expose it as a new Kubernetes service
  run             Run a particular image on the cluster
  set             Set specific features on objects
  explain         Get documentation for a resource
  get             Display one or many resources
  edit            Edit a resource on the server
  delete          Delete resources by file names, stdin, resources and names, or by resources and label selector

Deploy Commands: # команди розгортання
  rollout         Manage the rollout of a resource
  scale           Set a new size for a deployment, replica set, or replication controller
  autoscale       Auto-scale a deployment, replica set, stateful set, or replication controller

Cluster Management Commands: # команди керування кластером
  certificate     Modify certificate resources
  cluster-info    Display cluster information
  top             Display resource (CPU/memory) usage
  cordon          Mark node as unschedulable
  uncordon        Mark node as schedulable
  drain           Drain node in preparation for maintenance
  taint           Update the taints on one or more nodes

Troubleshooting and Debugging Commands: # команди пошуку та усунення проблем 
  describe        Show details of a specific resource or group of resources
  logs            Print the logs for a container in a pod
  attach          Attach to a running container
  exec            Execute a command in a container
  port-forward    Forward one or more local ports to a pod
  proxy           Run a proxy to the Kubernetes API server
  cp              Copy files and directories to and from containers
  auth            Inspect authorization
  debug           Create debugging sessions for troubleshooting workloads and nodes
  events          List events

Advanced Commands: # розширені
  diff            Diff the live version against a would-be applied version
  apply           Apply a configuration to a resource by file name or stdin
  patch           Update fields of a resource
  replace         Replace a resource by file name or stdin
  wait            Experimental: Wait for a specific condition on one or many resources
  kustomize       Build a kustomization target from a directory or URL

Settings Commands:
  label           Update the labels on a resource
  annotate        Update the annotations on a resource
  completion      Output shell completion code for the specified shell (bash, zsh, fish, or powershell)

Other Commands:
```
Для кожної задачі існує своя група команд `kubectl` та функція автоматичного доповнення — kubectl completion. Якщо не задано іншого опцією `--kubeconfig` конфігурацію доступу до кластеру (сертифікати, адреси, паролі та токени) `kubectl` бере ось з файлу `nano ~/.kube/config`  

2. Як працює kubectl

Для відображення поточного кластеру, або швидкого перемикання між кластерами можуть стати в нагоді утиліти [kube-ps1](https://github.com/jonmosco/kube-ps1), [kubectx and kubens](https://github.com/ahmetb/kubectx) або [K9s- Kubernetes CLI To Manage Your Clusters](https://k9scli.io/).
  
`kubectl explain [node, ns, pod]` - команда для повного опису об'єкта та його специфікації

`kubectl get namespaces -v 8` - дає уявлення послідовності взаємодії команди з API-сервером.
```bash
$ k get namespaces -v 8
# починається виконання з завантаження конфігураційного файлу:
I1128 22:32:38.832167   34247 loader.go:395] Config loaded from file:  /root/.kube/config  
# далі з налаштування GET робиться запит до серверу:
I1128 22:32:38.836140   34247 round_trippers.go:463] GET https://0.0.0.0:43297/api/v1/namespaces?limit=500
# ---
I1128 22:32:38.841762   34247 round_trippers.go:580]     Content-Type: application/json
# тут ми бачимо REST-запит та відповідь серверу (json payload) в скороченому вигляді (опція -v 9 для повного виводу payload) 
I1128 22:32:38.841863   34247 request.go:1212] Response Body: {"kind":"Table","apiVersion":"meta.k8s.io/v1","metadata":{"resourceVersion":"30330"},"columnDefinitions":[{"name":"Name","type":"string","format":"name","description":"Name must be unique within a namespace. Is required when creating resources, although some resources may allow a client to request the generation of an appropriate name automatically. Name is primarily intended for creation idempotence and configuration definition. Cannot be updated. More info: https://kubernetes.io/docs/concepts/overview/working-with-objects/names#names","priority":0},{"name":"Status","type":"string","format":"","description":"The status of the namespace","priority":0},{"name":"Age","type":"string","format":"","description":"CreationTimestamp is a timestamp representing the server time when this object was created. It is not guaranteed to be set in happens-before order across separate operations. Clients may not set this value. It is represented in RFC3339 form and is in UTC.\n\nPopulated by the system. Read-only. Null for lis [truncated 3587 chars]
NAME              STATUS   AGE
kube-system       Active   3d5h
default           Active   3d5h
kube-public       Active   3d5h
kube-node-lease   Active   3d5h
argocd            Active   3d3h
```

Змоделюємо роботу команди за допомогою `curl`:
```bash
# Зробимо доступним API-сервер командою 
$ k proxy&`
[1] 37976
Starting to serve on 127.0.0.1:8001
# Отримаємо доволі об'ємний вивід тому що kubectl використовує для цього кешування та інкримінацію    
$ curl http://127.0.0.1:8001/api/v1/namespaces
{
  "kind": "NamespaceList",
  "apiVersion": "v1",
  "metadata": {
    "resourceVersion": "30774"
  },
# ---
```
Розберемо як обійти обмеження застарілої команди прямим API-запитом:
```bash
$ k get componentstatuses 
Warning: v1 ComponentStatus is deprecated in v1.19+
NAME                 STATUS    MESSAGE   ERROR
etcd-0               Healthy             
controller-manager   Healthy   ok        
scheduler            Healthy   ok        

$ k get --raw='/readyz?verbose' 
[+]ping ok
[+]log ok
[+]etcd ok
[+]etcd-readiness ok

$ curl http://127.0.0.1:8001/livez\?verbose          
[+]ping ok
[+]log ok
[+]etcd ok
[+]poststarthook/start-kube-apiserver-admission-initializer ok

```

3. Початкові namespaces  
За замовчуванням Kubernetes створює [чотири namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/#initial-namespaces):
```bash
$ k get ns
NAME              STATUS   AGE
kube-system       Active   3d5h
default           Active   3d5h # spam - всі об'єкти що створені без вказання простору імен опиняються тут 
kube-public       Active   3d5h # публічно доступний простір імен для завдань управління кластером 
kube-node-lease   Active   3d5h # допомагає виявити відмову вузла

# В цьому namespace всі системні ресурси створені Kubernetes
$ k get all -n kube-system
```


4. Група команд для пошуку та перегляду ресурсів [Viewing and finding resources](https://kubernetes.io/docs/reference/kubectl/cheatsheet/#viewing-and-finding-resources):


API сервер приймає REST HTTP виклики у форматі payload json. Будь-який формат взаємодії з kubectl завжди закінчиться перетворенням
команд до передавання валідного маніфесту в json на API сервер.

`kubectl get [all, ns, service]` - команда пошуку та сортування. Допоможе провести огляд кластера, його ресурсів та об'єктів. Але слід враховувати, що ця команда показує тільки активні об'єкти, що відносяться до runtime- контейнерів.  `kubectl api-resources` - команда видає повний список ресурсів, що можна отримати командою `k get`. Тут зазначені ім'я, скорочення та тип ресурсів (специфікація для маніфестів). Якщо в стовпчику 'NAMESPACED' позначено `false` то ресурс доступний з усього кластеру а не в окремому namespace.   

Вивід команди можемо отримати:
- в табличному форматі `k get ns`  
- `k get ns -o json`
- `k get ns -o yaml`
Останні два формати по суті являють собою готові маніфести (файли специфікації)  

5. Створення об'єктів    

Маніфести ми можемо редагувати, писати з нуля або створювати з шаблонів, які можна заповнювати під час розгортання. А це вже перший крок до декларативного підходу що використовує [helm](https://helm.sh/) - нативний пакетний менеджер Kubernetes. Розглянемо приклад створення маніфесту поду, що буде запускати контейнер `nginx`:  
```bash
# спочатку запустимо з опцією --dry-run для запуску команду клієнтом без звернення на сервер на виводу її в форматі yaml 
# коли опускаємо повний шлях до контейнер-режестрі, то буде задіяний docker hub 
$ k run nginx --image nginx --dry-run=client -o yaml
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  labels:
    run: nginx
  name: nginx
spec:
  containers:
  - image: nginx
    name: nginx
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}

# якщо запустити команду без опції то буде створено под, що є імперативним підходом 
$ k run nginx --image nginx                         
pod/nginx created

# також ми можемо зберегти отриманий маніфест та виконати створення поду за допомогою наступних команд
$ k run nginx --image nginx --dry-run=client -o yaml | tee > nginx-pod.yaml
$ cat nginx-pod.yaml

# спробуємо створити под імперативною командою за допомогою файлу з маніфестом: 
$ k create -f nginx-pod.yaml 
Error from server (AlreadyExists): error when creating "nginx-pod.yaml": pods "nginx" already exists

# помилка бо такий под вже існує:
$ k get po
NAME    READY   STATUS    RESTARTS   AGE
nginx   1/1     Running   0          4m28s

# спробуємо іншу команду та отримаємо попередження, що команда очікує декларативний підхід :
$ k apply -f nginx-pod.yaml 
Warning: resource pods/nginx is missing the kubectl.kubernetes.io/last-applied-configuration annotation which is required by kubectl apply. kubectl apply should only be used on resources created declaratively by either kubectl create --save-config or kubectl apply. The missing annotation will be patched automatically.
pod/nginx configured

# команда виконана бо вона призначена для внесення змін та є декларативною, отже змінимо файл, додамо мітку з довільним ім'ям 
$ code nginx-pod.yaml 
  labels:
    run: nginx
    version: v1.0.0

# застосуємо команду ще раз
$ k apply -f nginx-pod.yaml
pod/nginx configured

# перевіримо под:
$ k get po --show-labels      
NAME    READY   STATUS    RESTARTS   AGE   LABELS
nginx   1/1     Running   0          17m   run=nginx,version=v1.0.0
```
Треба зауважити, що мітки, або labels - дуже потужний механізм в пошуку, вибору та багатьох інших системних призначень включаючи маршрутизацію трафіку. 

`kubectl apply` - декларативна команда що упорядковує операції та об'єднує стани визначені користувачем в маніфесті. 

Розгорнемо той самий контейнер за допомогою деплойменту:

```bash
$ k create deploy nginx --image nginx 
deployment.apps/nginx created

# перевіримо в поточному просторі імен (без -A) та побачимо, що ми отримали pod, deployment та replicaset
$ k get all
NAME                         READY   STATUS    RESTARTS   AGE
pod/nginx                    1/1     Running   0          34m
pod/nginx-77b4fdf86c-mskt9   1/1     Running   0          24s

NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.43.0.1    <none>        443/TCP   3d6h

NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nginx   1/1     1            1           24s

NAME                               DESIRED   CURRENT   READY   AGE
replicaset.apps/nginx-77b4fdf86c   1         1         1       24s

# зробимо розширений вивід 
$ k get po -o wide --show-labels 
NAME                     READY   STATUS    RESTARTS   AGE    IP            NODE                NOMINATED NODE   READINESS GATES   LABELS
nginx                    1/1     Running   0          40m    10.42.0.115   k3d-argo-server-0   <none>           <none>            run=nginx,version=v1.0.0
nginx-77b4fdf86c-mskt9   1/1     Running   0          6m9s   10.42.0.116   k3d-argo-server-0   <none>           <none>            app=nginx,pod-template-hash=77b4fdf86c

$ k get rs -o wide --show-labels
NAME               DESIRED   CURRENT   READY   AGE     CONTAINERS   IMAGES   SELECTOR                                 LABELS
nginx-77b4fdf86c   1         1         1       7m23s   nginx        nginx    app=nginx,pod-template-hash=77b4fdf86c   app=nginx,pod-template-hash=77b4fdf86c

$ k get deploy -o wide --show-labels
NAME    READY   UP-TO-DATE   AVAILABLE   AGE     CONTAINERS   IMAGES   SELECTOR    LABELS
nginx   1/1     1            1           7m34s   nginx        nginx    app=nginx   app=nginx

```
Зверніть увагу на значення хешу у полі селектор розширеного виводу, саме так робиться ключ за яким будується ієрархія об'єктів за допомогою міток.  

![Deployment](.img/app-nginx.png)  

Два лайфхаки по створенню об'єктів за допомогою:
- stdin
```bash
$ k apply -f - <<EOF        # вказуємо читати stdin до спеціального символу
heredoc> apiVersion: v1     # копіюємо контекст 
kind: Pod
metadata:
  creationTimestamp: null
  labels:
    run: nginx
    version: v1.0.0
  name: nginx
spec:
  containers:
  - image: nginx
    name: nginx
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}
heredoc> EOF                # вказуємо спеціальний символ
pod/nginx created           # отримуємо результат
```
- прямого посилання url
```bash
$ k apply -f https://raw.githubusercontent.com/.....app.yaml
```

6. Вибірка об'єктів
```bash
# робиться за допомогою прапорця l та вказанням мітки 
$ k get po -lapp=nginx -Lapp
NAME                     READY   STATUS    RESTARTS   AGE   APP
nginx-77b4fdf86c-mskt9   1/1     Running   0          28m   nginx
```

7. Видалення об'єктів
```bash
# дивимось що є
$ k get po
NAME                     READY   STATUS    RESTARTS   AGE
nginx                    1/1     Running   0          66m
nginx-77b4fdf86c-mskt9   1/1     Running   0          31m

# видаляємо за файлом маніфесту:
$ k delete -f nginx-pod.yaml 
pod "nginx" deleted

# перевіряємо результат:
$ k get po                  
NAME                     READY   STATUS    RESTARTS   AGE
nginx-77b4fdf86c-mskt9   1/1     Running   0          32m

# кожному процесу дається час 30 сек на завершення (grace-period). Якщо процес застряг можна використати примусове видалення без очікування.
$ k delete pod nginx-77b4fdf86c-mskt9 --grace-period=0 --force
Warning: Immediate deletion does not wait for confirmation that the running resource has been terminated. The resource may continue to run on the cluster indefinitely.
pod "nginx-77b4fdf86c-mskt9" force deleted
```

8. Команди для запитів стану, детального опису специфікації об'єкта, оновлення та внесення змін

`scale` - масштабування ресурсів забезпечує створення нових подів або їх видалення. Kubernetes також підтримує автомасштабування Pods. 

Запуск кількох реплік застосунку вимагає способу балансування трафіку між усіма ними. Сервіси мають вбудований балансувальник навантаження `loadbalancer`, який буде розподіляти мережевий трафік між усіма подами поточного деплойменту.

Сервіси будуть безперервно відстежувати запущені поди за допомогою `endpoints`, щоб переконатися, що трафік надсилається
тільки на доступні контейнери. Масштабування здійснюється шляхом зміни кількості реплік у деплойменті.

Коли у вас буде кілька екземплярів застосунку, ви зможете виконувати, так звані, `Rolling updates` — тобто, накочувати оновлення без простоїв — `zero downtime deployment`.

9. Взаємодія з нодами (Interacting with Nodes)  

Основні завдання експлуатації або життєвого циклу ноди — це створення і видалення, отримання стану і подій, підготовка ноди до обслуговування (maintenance), а також переведення ноди в спеціальний режим експлуатації.  

Команди для виведення серверу з експлуатації:  
- `top` — інформацію про утилізацію ресурсів  
```bash
$ kubectl top nodes
NAME                CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%   
k3d-argo-server-0   65m          1%     2450Mi          31%     
```
`describe` — які поди розміщуються наразі на ноді, події та помилки     
`cordon` — позначаємо ноду як невикористану планувальником для розміщення нових подів  
`drain` — запускає процес звільнення ноди від запущених на ній процесів і перенесення подів на сусідні ноди кластера  

10. Дебаг і взаємодія з контейнерами в подах. (Debugging and Formatting)

Для пошуку та усуненню проблем, а також дебагу складних комплексних ситуацій можна використати наступні команди:  
`kubectl debug` — потужний інструмент для дослідження не тільки подів і контейнерів, а й ноди, до якої зазвичай доступ обмежений. Дозволяє перегляд ресурсів кластера за допомогою інтерактивних контейнерів:  
- Створення копії наявного контейнера зі зміною певних атрибутів, наприклад, змінити тег контейнер іміджу на нову версію.  
- Додавання ефемерного контейнеру у вже запущений pod, наприклад, для додавання утиліт без перезапуску пода.  
- Створення нового pod, що працює в просторі імен ноди і має доступ до файлової системи та процесів сервера.     

`kubectl logs [Follow, tail, previous]` — для перегляду логів. Параметр `--all-containers` дозволяє отримати стрім логів з усіх контейнерів одночасною.  

`attach` та `exec` - команди для підключення до запущеного контейнеру та виконання в його середовищі команд. Слід врахувати,
що ці команди мають бути присутніми в контейнер іміджі. Отже, остання може запускатися в режимі інтерактивного терміналу, за умови наявності оболонки в контейнер іміджі. По суті ви потрапляєте в програмне оточення самого контейнера

## Pod та ресурси Kubernetes

`Pod` — це логічний хост для одного або декількох контейнерів, який інкапсулює сховище, мережу та інші ресурси, необхідні для роботи
контейнерів. Кожен pod у Kubernetes має унікальну` IP-адресу`, а контейнери в межах одного поду можуть взаємодіяти один з одним через локальний хост.  

`Single-container pod` використовується, коли для запуску програми достатньо одного контейнера   

`Multi-container pod` використовується, коли для запуску програми потрібно кілька контейнерів. Цей тип подів корисний для
складних додатків, які потребують окремих контейнерів для різних компонентів, таких як вебсервер і база даних, між якими забезпечується зв'язок в межах одного поду.

`init` — спеціалізований тип контейнеру, що використовується для виконання завдань ініціалізації перед запуском основного контейнера. Відповідальний за налаштування конфігураційних файлів або завантаження даних  

`sidecar`— спеціалізований тип контейнеру, що надає додаткової функціональності основному контейнеру: ведення журналів, проксі або моніторинг.  

При виборі типу контейнеру слід враховувати наступні фактори:
- масштабованість  
- вимоги до ресурсів   
- відмовостійкість  

**Типи контейнерів:**  
`ReplicaSets`—  використовуються щоб забезпечити постійну роботу потрібної кількості ідентичних подів, що може покращити масштабованість та відмовостійкість.    
`StatefulSets`— використовуються для додатків зі збереженням станів, які потребують постійного зберігання та впорядкованого розгортання, наприклад, бази даних.   
 
**Типи ресурсів:**  
`Deployment`— використовується для керування розгортанням і масштабуванням контейнерних додатків, гарантує, що вказана кількість реплік контейнера працює постійно, а також підтримує оновлення та rollback для безперебійного оновлення додатків.   
`ReplicasSet`— використовується для забезпечення постійної роботи вказаної кількості реплік контейнера. Набори реплік можуть використовуватися для горизонтального масштабування подів або для забезпечення високої доступності шляхом створення декількох реплік одного і того ж поду.  
`StatefulSet`— використовується для програм зі станом, які потребують стабільних мережевих ідентифікаторів та впорядкованого розгортання.   
`DaemonSet`— гарантують, що на кожному вузлі кластера працює певний модуль, що може бути корисним для запуску утиліт, таких як збирачі журналів або агенти моніторингу.  
`Services`—  визначає логічний набір подібних за функціональністю піддоменів, до яких можна звертатися через їхні імена. Вона дозволяє забезпечити стійку адресацію для робочих навантажень у кластері та забезпечує взаємодію між контейнерами, що входять до складу служби.  
`Ingresses` (Входи) — визначає правила маршрутизації трафіку зовнішнього світу до служб у кластері. Це дає змогу здійснювати управління трафіком, використовуючи правила, такі як маршрутизація за URL, вирішення імен та інші. Ingress дозволяє ефективно керувати зовнішнім доступом до додатків, що розгортані в Kubernetes.  
`Persistent Volumes` (Постійні томи, PV) — це механізм у Kubernetes, який надає стійкі зберігаючі об'єкти для контейнерів. Вони дозволяють зберігати дані поза межами контейнерів, щоб забезпечити постійність навіть під час перезапуску або перерозгортання контейнерів. Persistent Volumes можуть бути використані для зберігання інформації, такої як бази даних, файли конфігурації та інші дані, що потребують постійного зберігання.    

**Типи сервісів:**   
`clusterIP`— використовується для надання доступу до набору подів до інших подів у тому ж кластері. Цей тип сервісу надає стабільну IP-адресу та DNS-ім'я для доступу до вузлів, що може бути корисним для внутрішньої комунікації між різними компонентами програми.  
`nodePort` — відповідає за надання доступу до набору подів зовнішньому світу шляхом відкриття порту на кожному вузлі в кластері. Цей тип сервісу корисний для доступу до додатків ззовні кластера, наприклад, з веббраузера або іншого зовнішнього клієнта.  
`LoadBalancer`— спеціалізований тип сервісу для розподілу трафіку між набором подів за допомогою балансувальника навантаження, наданого хмарним провайдером.   
`ExternalName`— використовується для надання псевдоніму зовнішньому сервісу, такому як база даних або API, який не працює в кластері Kubernetes.  

`Custom Resource Definitions (CRD)` — розширює API Kubernetes, створюючи користувацькі ресурси та контролери. CRD дозволяють визначати власні типи ресурсів з власними властивостями та поведінкою, а
потім керувати цими ресурсами за допомогою інструментів та API Kubernetes. CRD особливо корисні для керування **базами даних**, **чергами повідомлень** або **моделями машинного навчання**. 

`CRD створюються` за допомогою маніфестів YAML, які визначають схему і поведінку кастомного ресурсу. Після визначення CRD ви можете використовувати інструменти та API Kubernetes для створення, оновлення та видалення екземплярів кастомного ресурсу, так само як і для вбудованих ресурсів Kubernetes, таких як модулі або служби.

`CRD дозволяють створювати` кастомні **контролери**, які можуть автоматизувати управління цими ресурсами. Контролери можуть виконувати такі дії як масштабування кількості реплік кастомного ресурсу, моніторинг стану або оновлення конфігурації на основі зовнішніх подій.

**Розгортання з нульовим часом простою**   
`Zero-downtime deployments` можна досягти, використовуючи стратегію   
- `rolling update` Kubernetes. Ця стратегія поступово замінює старі модулі новими, гарантуючи, що завжди є достатня кількість модулів для обробки трафіку. Стратегія `rolling update` також підтримує `rollbacks`, які дозволяють повернутися до попередньої версії програми, якщо виникають будь-які проблеми.
- `Canary deployments` передбачає створення нової версії програми і поступове перенаправлення частини трафіку на нову версію, зберігаючи при цьому більшу частину трафіку на існуючій версії. Це дозволяє протестувати нову версію в контрольованому середовищі, перш ніж розгортати її для всіх користувачів.  

**Контейнерних додатки:**  
`Helm` — це менеджер пакетів для Kubernetes, який спрощує розгортання та керування програмами за допомогою попередньо визначених *charts*. `Charts Helm` — це шаблони, які визначають конфігурацію та залежності програми, їх можна легко налаштувати та розгорнути за допомогою інструменту командного рядка helm. Helm забезпечує стандартизований спосіб керування програмами в Kubernetes і ними можна легко ділитися та повторно використовувати в різних проектах.

`Operators` — це фреймворки для створення та керування додатками Kubernetes з використанням кастомних ресурсів і контролерів. Оператори дозволяють автоматизувати складні завдання розгортання та управління, такі як масштабування, оновлення та моніторинг додатків, використовуючи кастомні ресурси, які визначають властивості та поведінку програми. Оператори можна створювати за допомогою мов програмування, таких як `Go` або `Python`, а розгортати і керувати ними можна як будь-якими іншими ресурсами Kubernetes  

`Operators та Helm` в Kubernetes інструментами, які взаємодоповнюють один одного та забезпечують різні рівні абстракції та кастомізації для розгортання та керування контейнеризованими програмами. Оператори корисні для керування складними додатками, які потребують спеціальної логіки та автоматизації, в той час як Helm чарти корисні для розгортання та керування додатками, які слідують стандартній конфігурації та шаблону розгортання.  

### Практична частина
