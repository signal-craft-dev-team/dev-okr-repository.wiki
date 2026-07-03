> [!NOTE]
> 버전 : v0.1<br>
> 작성일 : 26/07/03<br>
> 작성자 : 정현후<br>

---

### 목적
레이븐 머티리얼즈로부터 수집된 데이터를 기반으로 모델링 결과를 시각화하여 전달하는 파이프라인 구축

### 전체 구조
```mermaid
flowchart LR
    A["DB 검증"]
    B["추론 진행"]
    C["결과 저장"]
    D["대시보드 노출"]

    A --> B --> C --> D
```
- 기존의 데이터(모델링 결과물 수집 이전)는 VM에서 지속적으로 분석해서 결과를 DB로 저장한다.
- 실시간 데이터는 현재 5분 주기로 수집하고 있으므로, 5분 주기로 진행(주기와 동기화)
- 대시보드는 직접 구현하되, Grafana의 automatic baseline 그래프를 참고해서 제작

### 상세 구조
```mermaid
flowchart LR
    subgraph VM1["추론 인스턴스"]
        direction LR
        A["DB 조회<br>(inference_results 테이블)"]
        B["날짜 확인"]
        C["wav 데이터 조회<br>(audio_recordings 테이블)"]
        D["추론 진행"]
        E["결과 저장<br>(inference_results 테이블)"]

        subgraph ML["ML 모델 업데이트(GCS)"]
            D
        end

        A --> B --> C --> ML --> E
    end

    subgraph Dashboard1["대시보드"]
        direction LR
        F["기준 시간 필터링<br>(최소 1시간 ~ 최대 3일)"]
        G["결과 호출<br>(inference_results 테이블)"]
        H["시각화 확인"]

        F --> G --> H
    end

    VM1 o--o Dashboard1

    style ML stroke:#ff0000,stroke-width:4px
```

- 추론 VM은 DB 기반으로 오디오 파일을 스토리지에서 가져와서 모델에 입력을 넣은 뒤, 다시 추론 결과를 DB에 저장한다.
- 대시보드는 저장된 결과를 그래프 형태로 보여준다.(표현 방법은 하단 예시 참조)
![대시보드예시](https://grafana.com/media/docs/grafana-cloud/application-observability/application-observability-0-18.0-anomaly-1.png)

### 주요 지표
- 모델의 feature 값을 기반으로 그래프 표현(x축 : 시간, y축 : feature 값)이 가능한지 확인
- 모델 업로드 시 업데이트 된 버전으로 제대로 교체되는지 확인
- 동일 작업량에서의 VM 리소스 비용 비교 표 작성 필요
