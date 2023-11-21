## Основи Kubernetes

### Історія розвитку Kubernetes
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


### З чого почати вивчення Kubernetes
[Certified Kubernetes Administrator (CKA)](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)

