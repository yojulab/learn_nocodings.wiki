```mermaid
graph TD
    A[학습자] --> B[Webflow 코스 카탈로그]
    B --> C[코스 선택 및 결제]
    C --> D[Stripe 결제 처리]
    
    D --> E[Memberstack 회원 인증]
    E --> F[Bubble 학습 관리 시스템]
    
    F --> G[학습 콘텐츠 접근]
    G --> H[동영상 강의 시청]
    G --> I[과제 및 퀴즈 수행]
    G --> J[토론 게시판 참여]
    
    H --> K[진도율 자동 추적]
    I --> L[자동 채점 시스템]
    J --> M[커뮤니티 활동 점수]
    
    K --> N[Airtable 학습 데이터]
    L --> N
    M --> N
    
    N --> O[Zapier 진도 분석]
    O --> P{학습 진도 확인}
    
    P -->|순조| Q[격려 메시지 발송]
    P -->|지연| R[맞춤 학습 독려]
    P -->|완주| S[수료증 자동 발급]
    
    Q --> T[Gmail 개인화 메일]
    R --> U[SMS 리마인더]
    S --> V[PDF 수료증 생성]
    
    W[강사] --> X[Notion 강의 관리]
    X --> Y[강의 자료 업로드]
    X --> Z[학습자 진도 모니터링]
    X --> AA[Q&A 응답 관리]
    
    BB[관리자] --> CC[Make 분석 대시보드]
    CC --> DD[수강 통계 분석]
    CC --> EE[수익 분석]
    CC --> FF[학습 효과 측정]
    
    N --> CC
    
    style N fill:#e8f5e8
    style O fill:#e1f5fe
    style F fill:#f3e5f5
    style X fill:#e8f5e8
    style CC fill:#e1f5fe
    style D fill:#fff3e0
    style E fill:#fff3e0
```    