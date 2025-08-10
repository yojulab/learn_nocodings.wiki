```mermaid
graph TD
    A[웹사이트 방문자] --> B[Webflow 비영리 사이트]
    B --> C{참여 방식 선택}
    
    C -->|후원| D[후원 페이지]
    C -->|자원봉사| E[봉사 신청 페이지]
    C -->|뉴스레터| F[구독 신청]
    
    D --> G[Stripe 후원 결제]
    G --> H[Airtable 후원자 DB]
    H --> I[Zapier 후원 감사 자동화]
    
    I --> J[맞춤형 감사 메일]
    I --> K[세금 공제 영수증]
    I --> L[후원자 등급 업데이트]
    
    E --> M[Google Forms 봉사 신청]
    M --> N[Airtable 봉사자 DB]
    N --> O[Make 배경조사 워크플로우]
    
    O --> P{배경조사 결과}
    P -->|승인| Q[봉사자 온보딩]
    P -->|추가검토| R[추가 서류 요청]
    
    Q --> S[Notion 봉사 프로젝트 배정]
    S --> T[봉사 일정 Google Calendar]
    T --> U[리마인더 SMS 발송]
    
    F --> V[Mailchimp 뉴스레터 구독]
    V --> W[자동 환영 이메일]
    W --> X[월간 소식지 발송]
    
    Y[프로그램 매니저] --> Z[Bubble 활동 관리 대시보드]
    Z --> AA[프로젝트 현황 모니터링]
    Z --> BB[봉사자 활동 기록]
    Z --> CC[예산 및 후원금 추적]
    
    BB --> DD[봉사 시간 자동 집계]
    DD --> EE[봉사 인증서 발급]
    DD --> FF[우수 봉사자 선정]
    
    CC --> GG[재정 투명성 리포트]
    GG --> HH[Webflow 투명성 페이지 업데이트]
    
    II[연말] --> JJ[Make 연간 리포트 생성]
    JJ --> KK[후원자별 기부 내역]
    JJ --> LL[봉사자별 활동 요약]
    JJ --> MM[조직 성과 보고서]
    
    H --> JJ
    N --> JJ
    
    style H fill:#e8f5e8
    style N fill:#e8f5e8
    style I fill:#e1f5fe
    style O fill:#e1f5fe
    style Z fill:#f3e5f5
    style JJ fill:#e1f5fe
    style G fill:#fff3e0
    style V fill:#fff3e0
```    