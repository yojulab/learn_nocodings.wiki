```mermaid
graph TD
    A[채용 공고 게시] --> B[Webflow 채용 사이트]
    B --> C[지원자 지원서 제출]
    C --> D[Airtable 지원자 DB]
    
    D --> E[Zapier 자동 스크리닝]
    E --> F{지원 자격 확인}
    
    F -->|적격| G[1차 서류 합격]
    F -->|부적격| H[자동 불합격 통지]
    
    G --> I[HR팀 Slack 알림]
    I --> J[면접 일정 조율]
    J --> K[Calendly 면접 예약]
    
    K --> L[면접관에게 일정 공유]
    L --> M[Google Meet 면접 링크 생성]
    M --> N[지원자 면접 안내 발송]
    
    O[면접 진행] --> P[Notion 면접 평가지]
    P --> Q[면접 결과 기록]
    Q --> R{최종 결과}
    
    R -->|합격| S[채용 제안서 발송]
    R -->|불합격| T[정중한 거절 메일]
    R -->|보류| U[추가 검토 대기]
    
    S --> V[DocuSign 계약서 서명]
    V --> W[온보딩 프로세스 시작]
    
    W --> X[Bubble 신입사원 포털]
    X --> Y[필수 서류 업로드]
    X --> Z[교육 과정 안내]
    X --> AA[멘토 배정]
    
    BB[기존 직원] --> CC[Notion HR 포털]
    CC --> DD[휴가 신청]
    CC --> EE[급여명세서 조회]
    CC --> FF[성과 평가 참여]
    
    DD --> GG[Make 승인 워크플로우]
    GG --> HH[상급자 승인 요청]
    HH --> II[승인 결과 자동 통지]
    
    EE --> JJ[Google Sheets 급여 데이터]
    FF --> KK[Airtable 평가 결과]
    
    KK --> LL[연간 성과 리포트]
    LL --> MM[승진/보상 검토]
    
    style D fill:#e8f5e8
    style E fill:#e1f5fe
    style P fill:#e8f5e8
    style X fill:#f3e5f5
    style CC fill:#e8f5e8
    style GG fill:#e1f5fe
    style V fill:#fff3e0
```