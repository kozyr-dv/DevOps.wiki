## Історія розвитку Kubernetes
- **Початок:** `Квітень 2015 року` — вийшла публікація від Google [Large-scale cluster management with Borg](./img/Large-scale-cluster.pdf) (Керування великомасштабним кластером у Google з використанням Borg).  

![Borg](.img/borg.png)
- `2003-2004` — Google представила систему Borg System - великомасштабна внутрішня система управління кластерами Google.  
- `2013` — Google анонсували публікацію системи `Omega:` flexible, scalable schedulers for large compute clusters - Для вирішення проблем зростаючого масштабу і необхідності швидкого реагування на мінливі вимоги.  

![Omega](.img/omega.png) 
- `2014` — в офіційному блозі Google з'являється замітка про `Kubernetes`. Менеджер контейнерів з відкритим вихідним кодом. 7 червня було зроблено перший коміт в офіційний репозиторій Kubernetes на github, а протягом місяця приєдналися до Kubernetes спільноти: `Microsoft`, `RedHat`, `IBM`, `Docker`.  
- `21 липня 2015` — перший реліз [Kubernetes](https://github.com/kubernetes/kubernetes). Google та Linux Foundation кооперуються у форматі CNCF. Долучається Huawei, стартує перша, всесвітньо відома, конференція Kubecon 2015 у Сан-Франциско.  

![Kubernetes GitHub](.img/gh_kuber.png) 
- `2016` — Kubernetes стає мейнстримом, стартує європейська конференція Kubecon, виходить перша версія пакетного менеджера Helm(де-факто стандарт поширення додатків під Kubernetes). Microsoft Windows server отримує підтримку в Kubernetes. `Pokémon GO` — це мобільний застосунок-гра в доповненій реальності, що базуються на GKE (Google Kubernetes Engine).

![pokemon](.img/pokemon.png) 
- `2017` — зародження [Service Mesh Istio](https://istio.io/latest/about/service-mesh/) — відкрита технологія, що забезпечує безшовне з'єднання, управління і захист мереж різних мікросервісів. Цим започатковано цілу екосистему, що охоплює аспекти Kubernetes networking, безпеки та управління трафіком у кластері. `Docker` включає Kubernetes як офіційний альтернативний оркестратор свого Docker Swarm. `Azure і AWS` запускають свій хмарний менеджмент сервіс для Kubernetes. Анонсовано [Kubeflow](https://www.kubeflow.org/) — стек машинного навчання під Kubernetes.

![istio](.img/istio.png) 


## З чого почати вивчення Kubernetes
1. План вивчення з нуля можна скласти на базі матеріалу [Certified Kubernetes Administrator (CKA)](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)  

![Competencies](.img/competencies.png)  

2. Linux Foundation пропонує Learning Path з 30 великих тем, починаючи з основ операційної системи Linux, Хмарних обчислень, Kubernetes, і Gitops  

3. Максимальний фокус адміністратора Kubernetes на [Core Concepts](https://kubernetes.io/uk/docs/concepts/)

![core_concept](.img/core_concept.png) 

4. `Networking` або мережевий рівень — мережева підсистема Linux, на базі якої реалізовано Kubernetes networking, напевно, один з найскладніших аспектів як для вивчення, розуміння і правильного налаштування.   

![Networking](.img/networking.png)

5. `Для DevOps` важливо розібратися в ключових моментах мережевої взаємодії рівня L3-L4 через CNI (container Network interface),iptables/ipvs і eBPF.  
 - `Kubernetes Ingress` — забезпечує балансування та термінування SSL і віртуальний хостинг на основі імен. Призначений для HTTP/HTTPS  
 - `Kubernetes Service` — це абстракції над мережевою підсистемою. Призначений для TCP/UDP трафіку.
 - `API Gateways і Service Mesh` - Маршрутизація в Kubernetes  

![K_gateway](.img/k_gateway.png) 

6. `Для розробників` — акцент на дизайн пода (pod), найменшої одиниці управління в Kubernetes. У поді живе контейнер. І дизайн життєвого циклу контейнера, одне з основних завдань для ефективності використання Kubernetes як оркестратора. `Конфігурація і Observability` — розуміння як налаштовувати систему, а також мати можливість відстежувати, як ця система працює після запуску. Потрібно зібрати метрики та логи для повного розуміння стану. Чи все працює як задумано.  

7. `Для фахівця безпеки` — запобігання потенційним вразливостям, моніторинг і аналіз поточного стану системи, виявлення аномалій. Розуміння повного циклу функціонування системи. Має вміти установку та налаштування безпеки кластеру.

![Alt text](.img/devsecops.png) 

## Kubernetes та DevOps
