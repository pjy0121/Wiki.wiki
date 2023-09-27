## Kubernetes(k8s)

- k8s Architecture
![k8s Architecture](https://devopscube.com/wp-content/uploads/2022/12/k8s-architecture.drawio-1.png)

**시스템 구성 요소**<br>
   (1) 노드(Node, Minion) : 쿠버네티스가 설치된 물리/가상의 머신. 컨테이너를 실행하는 환경<br>
   (2) 클러스터(Cluster) : 단일 노드의 부하나 Failure에 따른 문제를 해결하기 위해 여러 노드들로 구성해 놓은 그룹<br>
   (3) 마스터(Master) : 클러스터의 노드들을 살피고 오케스트레이션을 책임지는 노드. 마스터와 구분하기 위해 클러스터 내의 노드들을 워커 노드라고 부른다.<br>
   (4) Pod : 어플리케이션의 단일 인스턴스. 쿠버네티스 object 중 가장 작은 단위로, 어플리케이션이 배포된 하나의 컨테이너가 Pod로 캡슐화된다.
    
**프레임워크 구성 요소**<br>
   (1) API Server : 쿠버네티스의 프론트엔드로, 쿠버네티스 클러스터와 상호작용하기 위한 Command Line Interfaces. 마스터에서 구동된다.<br>
   (2) etcd Key-Value Store : 신뢰성있는 분산 key-value 저장소로, 마스터들 간의 충돌이나 클러스터 내 lock을 위한 정보를 포함한 클러스터 관리에 필요한 모든 데이터가 저장된다. 마스터에 위치한다.<br>
   (3) Scheduler : 여러 노드들에 컨테이너를 분산하여 할당해주는 역할을 하는 스케줄러. 새로 생성된 컨테이너들을 찾아 적절한 노드에 할당해준다. 마스터에서 구동된다.<br>
   (4) Controller : 오케스트레이션 관리자. 노드, 컨테이너 등 특정 엔드포인트의 다운을 인지하고 해당 시나리오에 따른 대응을 한다. 마스터에서 구동된다.<br>
   (5) Container Runtime : 컨테이너 실행을 위한 소프트웨어 도구 집합. 워커 노드에서 구동된다.    ex) Docker, rkt, CRI-O 등<br>
   (6) Kubelet : 클러스터 내 노드들에서 실행되는 에이전트. 컨테이너들이 정상적으로 실행되고 있는지를 확인한다.<br>
   (7) kubectl(kube command line tool) : 쿠버네티스 클러스터 관리 및 모니터링을 위한 Command Line 명령어 실행 도구<br>

   명령어 예시)

   ```yaml
   kubectl run nginx --image nginx    # Docker Hub 또는 조직 내 공용 저장소로부터 nginx Image를 다운로드 받아 nginx Pod 생성
   kubectl cluster-info
   kubectl get pods
   kubectl get nodes
   ```
   명령어 모음 참고 : https://blog.voidmainvoid.net/146

- 동작 원리

   (1) 마스터에서는 kube-apiserver(API Server)가 구동되고 워커 노드에는 kubelet 에이전트가 구동된다.<br>
   (2) kubelet 에이전트는 kube-apiserver에 주기적으로 heartbeat 메시지를 보내고 마스터의 요청을 받아 작업을 수행한다.<br>
   (3) 수집된 모든 정보는 마스터에 있는 Key-Value Store(주로 etcd 프레임워크가 사용됨)에 저장된다.<br>
   (4) 어플리케이션이 배포된 컨테이너는 Pod라는 단위로 캡슐화된다.<br>
   (5) Pod는 보통 컨테이너와 1대1 관계이지만 드믈게 특정 컨테이너를 실행하기 위한 여러 Helper 컨테이너들이 한 Pod에 함께 들어갈 수도 있다.<br>
   (6) 하나의 컨테이너도 하나의 Pod로 캡슐화하는 이유는 장기적으로 변경과 확장을 고려할 때 좋기 때문이다.<br>
   (7) 쿠버네티스 클러스터, Pod 간 통신을 위해서는 각자에 고유한 IP 주소가 배정되어야 한다. 쿠버네티스 자체적으로는 이를 위한 기능을 지원하지 않으므로 Calico, Flannel 등의 CNI(Container Network Interface) 플러그인을 이용하여 각 클러스터와 Pod에 IP를 할당해야 한다.<br>
   (8) 같은 Pod에 속한 두 컨테이너는 같은 네트워크에 있기 때문에 서로 직접 통신할 수 있고 저장 공간을 공유할 수 있으며, 함께 생성되고 함께 파괴된다.<br>
   (9) 다른 Pod끼리는 고유 IP 주소를 통해 통신할 수 있지만 이 IP는 Pod가 제거되었다가 다시 만들어지면 변하는 값이므로 주로 DNS 이름을 통해 통신한다.<br>


### ⭕ 왜 쿠버네티스를 사용하는가?
현재 하나의 웹 어플리케이션을 특정 서버에 배포하고 있다고 가정해보자. 즉 클러스터 내에 단일 노드가 있고 그 안에 단일 웹 앱 인스턴스를 돌리는 Pod가 1개 있는 상황이다.<br>

(1) 사용자 수의 증가<br>
사용자 수가 늘어나면 부하를 감당할 수 있도록 웹 앱을 여러 인스턴스로 확장(Scale-up)해야 한다. 이 때 여러 개의 Pod가 각각 단일 웹 앱 인스턴스를 실행하게 하고 중간에 Load Balancer를 둔다.<br>
<<그림 추가>><br>

(2) 배포 복잡도 증가<br>
웹 애플리케이션을 배포할 때 DB나 로거 등 함께 배포해야 되는 것들이 많아졌다. 이들 각각을 하나의 컨테이너에 담아 배포한다면 인스턴스를 확장할 때 여러 개의 컨테이너를 동시에 추가해줘야 된다.<br>
따라서 쿠버네티스를 통해 Helper 컨테이너들까지 포함해 하나의 Pod로 구성하면 Pod 단위로 확장할 수 있다.<br>
<<그림 추가>><br>

(3) 서버의 용량 부족<br>
사용자 수가 점점 늘어나고 Pod 수를 늘려가다보니 서버의 용량이 부족해졌다. 이 경우 노드를 추가하여 기존 노드와 똑같은 Pod들을 두는 방식으로 계속 확장할 수 있다.<br>
이런 식으로 여러 개의 노드로 이루어진 클러스터를 구성한다.<br>
<<그림 추가>><br>

(4) 분산 서버의 가용성 관리<br>
이렇게 분산된 노드들에 배포된 웹 애플리케이션에 대해 기존의 Load Balancer는 사용할 수 없다.<br>
따라서 쿠버네티스는 분산 환경에서 서버의 물리적 위치에 관계 없이 논리적인 구성으로 Pod 단위의 Load Balancing 기능과 노드들, Pod들의 상태를 모니터링하고 가용성 관리를 해주는 기능들을 제공한다.<br>

(5) 버전 업그레이드 발생
새로운 버전을 개발했을 경우 이를 운영 환경에서 돌아가고 있는 인스턴스들로 배포해야 한다.<br>
한 번에 모든 인스턴스들을 내리고 배포하고 싶을 수도 있고(Recreate) 사용자들에게 영향이 덜 가도록 하기 위해 각 인스턴스들에 순차적으로 배포하고 싶을 수도 있다(RollingUpdate). 쿠버네티스는 Deployment라는 단위를 통해 버전 관리와 배포 전략 관리를 매우 쉽게 할 수 있는 기능을 제공한다.


- 쿠버네티스 객체 생성을 위한 yaml file

   **top level fields**

     - apiVersion : 쿠버네티스 객체를 생성하는 데 사용할 API의 버전
     - kind : 만들고자 하는 쿠버네티스 객체의 유형

        ex)
        kind | apiVersion
        -----|-----
        POD | v1
        Service | v1
        ReplicaSet | apps/v1
        Deployment | apps/v1
     
     - metadata : 객체에 대한 정보
     - spec : 객체에 대한 추가 정보

   ```yaml
   ### pod-definition.yml ###

   apiVersion: v1
   kind: Pod
   metadata:
     name: myapp-pod
     labels:    # labels 아래에는 사용자가 원하는 어떤 field든 추가 가능
       app: myapp
       type: webapp
   spec:
     containers:
       - name: nginx-container
         image: nginx
   ```

   **객체 생성 명령어**

   ```yaml
   kubectl create -f pod-definition.yml
                 or
   kubectl apply -f pod-definition.yml

   ## 출력 ##
   # pod/myapp-pod created
   ```


- k8s Controllers

   **Replication Controller**<br>
   : 하나의 pod를 여러 개 실행하는 동작을 담당하는 컨트롤러. 이제는 selector를 반드시 포함하는 **ReplicaSet**으로 대체되고 있다.<br>
   특정 pod가 항상 하나 이상 실행되고 있음을 보장하고 여러 pod 간 Load Balancing을 Load Balancing을 해준다. ReplicationController 혹은 ReplicaSet을 실행하면 그 순간 지정된 replicas 만큼 pod들이 생성되며, 이 중 몇 개를 삭제해도 다시 지정된 수만큼 생긴다. 반대로, selector에서 지정된 label과 일치하는 pod을 직접 만든다면 이 pod는 자동으로 중단되며 곧 제거된다. ReplicationController 혹은 ReplicaSet을 제거하면 돌고 있던 pod들도 함께 제거된다.
   
   ```yaml
   ### rs-definition.yml ###

   apiVersion: apps/v1
   kind: ReplicaSet
   metadata:
     name: myapp-rs
     labels:
       app: myapp
       type: webapp-rs
   spec:
     replicas: 3
     selector:
       matchLabels:    # 일치하는 label들을 가진 pod들을 모니터링 대상으로 삼고 복제본 수를 유지함
         type: webapp
     template:
       # pod-definition.yml의 metadata와 spec을 그대로 가져옴
       metadata:
         name: myapp-pod
         labels:
           app: myapp
           type: webapp
       spec:
         containers:
         - name: nginx-container
           image: nginx
   ```

   **Deployment**<br>
   : 어플리케이션의 배포와 업데이트를 관리하기 위한 단위. RollingUpdate와 Rollback과 같은 배포 기능을 제공한다.<br>
   '업데이트' 혹은 '새로운 배포'라는 것은 어플리케이션의 신규 변경점 반영뿐아니라 replica 수 변경, label 변경, 특정 docker 컨테이너의 image 변경 등을 포함한다. Deployment를 생성하면 자동으로 ReplicaSet을 생성하여 pod들을 관리하며, kind를 제외하면 yaml 파일의 내용이 ReplicaSet과 동일하다.
   
   **Service**<br>
   : 쿠버네티스 환경에서 클러스터에 구성된 쿠버네티스 객체들에 대한 네트워크 접근 방법을 정의하고 관리하기 위한 객체. 서비스의 selector에 특정 label을 지정하면 그 label에 속하는 pod들이 서비스의 end point들이 된다. 만약 end point가 0이라면 label이 제대로 설정되지 않았다는 뜻이다.

   ```yaml
   ### service-definition.yml ###

   apiVersion: v1
   kind: Service
   metadata:
     name: myapp-service
   spec:
      # depends on the type of service 
      # ...
   ```

   - ClusterIP<br>
   : 클러스터 내부에 가상 IP를 만들고 동일한 역할을 하는 pod들에 하나의 인터페이스로 접근할 수 있는 기능을 통해 pod들 간 통신이 가능하도록 해주는 서비스. ClusterIP의 특정 포트로 들어온 트래픽을 지정된 label을 가진 pod들 중 하나를 선택하여 target port로 forwarding 해준다. 특정 어플리케이션에 메시지를 보내고 싶을 때 어플리케이션의 pod들을 모니터링하고 있는 ClusterIP 서비스에 메시지를 보내면 ClusterIP가 Load Balancing을 해서 해당 어플리케이션이 떠 있는 pod들 중 하나로 보내준다. (Load Balancing 알고리즘은 없고 round-robin 방식으로 트래픽을 forwarding할 pod를 선정한다.)

   https://www.google.com/url?sa=i&url=https%3A%2F%2Fnigelpoulton.com%2Fexplained-kubernetes-service-ports%2F&psig=AOvVaw07LBOHQvg5vXr4nVtGvXg_&ust=1695884031621000&source=images&cd=vfe&opi=89978449&ved=0CBAQjRxqGAoTCJjB1L2ayoEDFQAAAAAdAAAAABDMAg

   ```yaml
   spec:
     type: ClusterIP    # default이므로 생략 가능
     ports:    # 하나의 service는 여러 port들을 listening 가능
     - targetPort: 80    # 없으면 port와 동일하게 설정
       port: 80    # 필수
     selector:
       app: myapp
       type: webapp
   ```

   - NodePort<br>
   : 노드의 특정 Port로 들어온 요청이 내부 Pod로 접근 가능하도록 해주는 서비스. 특정 pod에 웹 서버 컨테이너가 떠 있다고 가정하자. 사용자는 브라우저에 해당 pod의 IP가 아닌 노드의 IP와 특정 port가 포함된 URL을 이용하여 접속한다. NodePort 서비스는 특정 node port를 Listening하고 있다가 해당 port로 들어오는 모든 트래픽을 지정된 label을 가진 pod들 중 하나를 선택하여 target port로 forwarding 해준다. (정확히는 NodePort 서비스가 생성될 때 ClusterIP 서비스도 생성되므로 NodePort 서비스는 ClusterIP 서비스로 트래픽을 forwarding한다.)
   https://ap-northeast-2-02900067-view.menlosecurity.com/c/0/i/aHR0cHM6Ly9pbWcxLmRhdW1jZG4ubmV0L3RodW1iL1IxMjgweDAvP3Njb2RlPW10aXN0b3J5MiZmbmFtZT1odHRwcyUzQSUyRiUyRmJsb2cua2FrYW9jZG4ubmV0JTJGZG4lMkZtTUREdSUyRmJ0cTRyeUZLNW1WJTJGQkNsaGlsa2dQbG1teGNLWmlUdFJkMSUyRmltZy5wbmc~

   ```yaml
   spec:
     type: NodePort
     ports:
     - targetPort: 80    # 없으면 port와 동일하게 설정
       port: 80    # 필수
       nodePort: 30008    # 없으면 30000 ~ 32767 중 free port로 자동 설정
     selector:
       app: myapp
       type: webapp
   ```

   - Load Balancer<br>
   : 클러스터 내부의 어플리케이션에 하나의 도메인으로 접근할 수 있도록 해주는 서비스. 사용자가 특정 어플리케이션에 도메인 주소를 통해 접근하면 클러스터를 구성하는 노드들 중 하나를 선택하고 그 안에 있는 pod에 접근할 수 있도록 해줌으로써 부하를 분산시킨다. 클러스터 내에서 여러 어플리케이션이 돌아가고 있을 경우 각 어플리케이션에 대한 routing 및 부하 분산도 가능하다. Load Balancer 서비스는 클라우드 업체(AWS, GCP, Azure 등)가 제공하는 Load Balancer 리소스를 사용하여 동작하기 때문에 클라우드 환경에서만 사용할 수 있으며, On-premise 환경에서는 다른 Load Balancing 솔루션을 이용해야 한다.
   
   https://help-static-aliyun-doc.aliyuncs.com/assets/img/en-US/1961795661/p481827.png

   ```yaml
   spec:
     type: LoadBalancer
     ports:
     - targetPort: 80    # 없으면 port와 동일하게 설정
       port: 80    # 필수
       nodePort: 30008    # 없으면 30000 ~ 32767 중 free port로 자동 설정
   ```

### ⭕ 쿠버네티스의 배포 전략
모든 인스턴스를 한 번에 내린 다음 새로운 버전의 인스턴스들을 올리는 방식인 Recreate는 새로운 인스턴스들이 시작되는 동안 시스템이 다운 상태가 되는 문제가 있다. 
따라서 쿠버네티스에서는 인스턴스 하나를 내리고 새로운 버전 인스턴스 하나를 올리는 식으로 반복하는 RollingUpdate가 default 배포 전략이다. 한 번에 내리거나 올리는 인스턴스 수는 조정할 수 있다. 특정 deployment를 업데이트하여 새로운 배포가 시작되면 Deployment 객체는 내부적으로 빈 ReplicaSet을 생성한 후 기존 ReplicaSet에 있던 pod들을 복제한다.<br> 
<<그림 추가>><br>
Recreate 전략이라면 모든 pod들을 한 번에 복제할 것이고, RollingUpdate 전략이라면 기존 ReplicaSet에 있던 pod를 새로운 ReplicaSet에 복제 후 기존 pod를 제거하는 과정을 반복할 것이다.

다음 명령어를 통해 배포 상태와 기록을 확인할 수 있다.
```yaml
kubectl rollout status deployment/my-deployment
kubectl rollout history deployment/my-deployment
```

배포(Rollout)를 Rollback하고 싶은 경우 다음 명령어를 사용하면 기존 ReplicaSet과 pod들을 복원한다. Rollback 시 특이한 점은 Revision을 이전으로 되돌리는 게 아니라 새로운 Revision을 만든다는 것이다. Revision 2에서 배포를 한 후 Revision 3인 상태에서 Rollback을 하면 Revision 3의 기록은 그대로 남고, Revision 2의 기록이 Revision 4로 변경된다. 만약 Deployment에 문제가 있어 배포가 실패해도 일부 pod들만 죽고 나머지 pod들은 기존 Revision을 유지한 채 살아있기 때문에 end user는 별로 영향을 받지 않는다.
 
```yaml
kubectl rollout undo deployment/my-deployment
```