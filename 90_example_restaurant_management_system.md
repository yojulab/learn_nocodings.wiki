```mermaid
graph TD
    A[고객] --> B[Bubble 예약 웹앱]
    B --> C[예약 정보 입력]
    C --> D{예약 가능 여부 확인}
    
    D -->|가능| E[예약 확정]
    D -->|불가능| F[대안 시간 제안]
    
    E --> G[Airtable 예약 DB 저장]
    G --> H[Zapier 자동화 트리거]
    
    H --> I[고객 SMS 확인]
    H --> J[직원 Slack 알림]
    H --> K[Google Calendar 일정 추가]
    
    L[레스토랑 직원] --> M[Notion 운영 대시보드]
    M --> N[일일 예약 현황 확인]
    M --> O[테이블 배치 관리]
    M --> P[메뉴 재고 관리]
    
    Q[예약 당일] --> R{고객 도착 확인}
    R -->|도착| S[테이블 배정]
    R -->|지연| T[대기 시간 안내]
    R -->|취소| U[테이블 재배정]
    
    S --> V[주문 접수]
    V --> W[주방 주문 전달]
    W --> X[서빙 완료]
    X --> Y[결제 처리]
    
    Y --> Z[Stripe 결제 연동]
    Z --> AA[영수증 자동 발송]
    AA --> BB[고객 만족도 설문]
    
    BB --> CC[피드백 Airtable 저장]
    CC --> DD[Make로 리뷰 분석]
    DD --> EE[운영 개선 인사이트]
    
    style G fill:#e8f5e8
    style H fill:#e1f5fe
    style B fill:#f3e5f5
    style M fill:#e8f5e8
    style Z fill:#fff3e0
    style DD fill:#e1f5fe
```    