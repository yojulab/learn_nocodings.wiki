```mermaid
graph TD
    A[웹사이트 방문자] --> B[Webflow 랜딩페이지]
    B --> C[문의 폼 작성]
    C --> D[Airtable CRM 데이터베이스]
    
    D --> E[Zapier 자동화]
    E --> F[Slack 알림]
    E --> G[Gmail 자동 응답]
    E --> H[Google Calendar 일정 생성]
    
    I[영업팀] --> J[Airtable에서 고객 정보 확인]
    J --> K{고객 단계 판단}
    K -->|잠재고객| L[이메일 시퀀스 발송]
    K -->|관심고객| M[개별 미팅 스케줄링]
    K -->|계약고객| N[계약 프로세스 진행]
    
    L --> O[Mailchimp 이메일 캠페인]
    M --> P[Calendly 미팅 예약]
    N --> Q[DocuSign 계약서 발송]
    
    O --> R[고객 반응 추적]
    P --> S[미팅 후 결과 업데이트]
    Q --> T[계약 완료 후 온보딩]
    
    R --> D
    S --> D
    T --> U[고객 성공 관리 시작]
    
    style D fill:#e8f5e8
    style E fill:#e1f5fe
    style B fill:#f3e5f5
    style O fill:#fff3e0
    style P fill:#fff3e0
    style Q fill:#fff3e0
```