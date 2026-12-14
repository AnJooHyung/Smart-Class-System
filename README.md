# AIoT 스마트 클래스 관리 시스템 - Backend

얼굴 인식으로 대리 출석을 막고, 자세 분석으로 학생의 수업 집중도를 보여주는 AIoT 강의실 관리 시스템입니다.

- 진행 기간: 2026.01 ~ 2026.02
- 팀 구성: Backend 2명, Frontend 2명, AI 1명
- 담당: Backend (백엔드 코드의 약 70% 작성, API 13개)
- 수상: 사물인터넷 플랫폼 활용 개발자 챌린지 우수상
- 원본 저장소: [26-AIoT/BackEnd](https://github.com/26-AIoT/BackEnd)

## 기술 스택

- Java, Spring Boot 4
- Spring Data JPA, MySQL
- Mobius (oneM2M IoT 플랫폼)
- WebSocket

## 동작 흐름

```
교실 카메라 → Edge AI (얼굴 임베딩, 자세 분석)
          → Mobius → 백엔드 (/api/ai/data)
          → 학생 식별, 출석·집중도 저장
          → 교사 대시보드
```

영상은 서버로 보내지 않고, Edge AI에서 분석한 ID와 숫자 데이터만 받습니다.

## 주요 기능

- 교사: 강의실 생성, 수업 시작/종료, 대시보드, 학생별 집중도 조회, 재검증 요청
- 학생: 회원가입, 로그인, 강의실 참여
- AI 데이터 수신: 얼굴 벡터 코사인 유사도로 학생 식별, 출석·집중도 기록

## 내가 해결한 문제

**프레임마다 모든 학생과 얼굴을 비교하는 문제**

프레임 데이터가 들어올 때마다 전체 학생의 얼굴 벡터와 코사인 유사도를 계산하고 있어서, 학생이 많아질수록 계산이 늘어났습니다. AI 쪽에서 같은 사람에게 같은 추적 라벨을 붙여준다는 점을 이용해, 처음 한 번만 전체 비교를 하고 결과를 `ConcurrentHashMap`에 저장해서 다음 프레임부터는 계산을 건너뛰도록 했습니다.

다만 대리 출석을 막는 서비스라 한 번 확인하고 끝까지 믿는 건 위험하다고 생각했습니다. 그래서 교사가 재검증을 요청하면 다시 비교하고, 유사도가 0.4보다 낮으면 다른 사람으로 보고 집중도를 0점 처리하도록 했습니다.

집중도 로그는 강의실과 학생으로 조회하는 경우가 많아서 두 컬럼에 복합 인덱스를 걸었습니다.

## 패키지 구조

```
com.AIoT.Back
├── config      # Mobius, Security, Web 설정
├── controller  # AI, 교사, 학생 API
├── domain      # 강의실, 학생, 출석, 집중도 로그 등
├── repository
├── service     # AiAnalysisService (학생 식별, 집중도 처리)
└── utils       # 공통 응답, 전역 예외 처리
```

## 실행 방법

MySQL에 `aioT` 데이터베이스를 만들고 환경변수를 설정한 뒤 실행합니다.

```bash
export DB_USERNAME=root
export DB_PASSWORD=비밀번호

./gradlew bootRun
```
