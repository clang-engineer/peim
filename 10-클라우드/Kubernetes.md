# Kubernetes

컨테이너 워크로드의 배치·복제·장애 복구·연결을 자동화하는 오케스트레이션 플랫폼이다.

```text
사용자 → API Server ↔ etcd(클러스터 상태)
             ├─ Controller(상태 조정)
             ├─ Scheduler(Node 선택)
             └─ kubelet(Worker Node)
                  └─ Container Runtime → Pod

Service → 선택된 Pod에 안정적인 접근점 제공
```

| 구성요소 | 핵심 역할 |
|---|---|
| Pod | 하나 이상의 Container를 함께 실행하는 기본 배치 단위 |
| Deployment | 원하는 복제본·버전 및 롤링 업데이트 관리 |
| Service | Pod 변경에도 안정적인 접근점 제공 |
| HPA | 부하 등 지표에 따라 Pod 복제본 수 자동 조정 |

Controller는 실제 상태를 선언한 목표 상태로 조정한다. Scheduler는 Node를 선택하고 kubelet은 Node에서 Pod 실행을 관리한다. Deployment의 복제 유지와 HPA의 복제 수 조절은 역할이 다르다. Kubernetes가 데이터 정합성이나 재해복구까지 보장하지는 않는다.


→ [클라우드 전체지도](00-전체.md)
