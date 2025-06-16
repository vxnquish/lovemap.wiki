## 🧩 주요 기능 상세

## 1. 🤖 AI 연애 상담

### 기능 설명

<img src="https://github.com/user-attachments/assets/161cf5f9-1fb1-442f-82a3-08a57d78f723" alt="홈화면 ⮕ 연애상담 페이지" width="200"/>
<img src="https://github.com/user-attachments/assets/0694d2e4-f74c-4de5-a922-bc2f1b4d9eee" alt="연애 상담 페이지" width="300"/>


- 사용자의 연애 고민을 AI가 분석하여 맞춤형 조언 제공
- Together.ai (Groq 기반) API를 활용한 자연어 처리
- 채팅 인터페이스를 통한 직관적인 상담 경험

### 상세 프로세스
###  1. **고민 입력**: 사용자가 텍스트로 연애 고민 작성

사용자가 연애 고민을 텍스트로 작성합니다.  
   └ 예: `"고백하고 싶은데 타이밍을 못 잡겠어요"`  
⮕ "상담하기" 버튼 클릭

<img src="https://github.com/user-attachments/assets/51b28e4e-7abb-4469-8c6c-0d5422018c1b" alt="연애 고민 입력 후 상담하기 버튼 클릭" width="400"/>

💻 프론트엔드: 입력값을 백엔드로 전송
 
   └ `POST /api/ai/consult`

   ⮕ 입력 내용을 JSON 형태로 직렬화

### 2. **AI 분석**: 입력된 내용을 자연어 처리하여 상황 분석


🧠 백엔드: Spring Boot 서버에서  API 호출
  
   └ 외부 연동: Together.ai (Groq 기반)

   ⮕ 사용자 입력을 자연어 형태로 AI에 전달


<img src="https://github.com/user-attachments/assets/88454c30-6222-4dc0-b8cf-6dacc556f848" alt="AI 답변 생성중" width="400"/>


###  3. **조언 생성**: 상황에 맞는 구체적인 조언 생성

🤖 AI 응답 수신
 
   └ 예: "상대의 반응을 보며 자연스럽게 대화를 시작해보세요."

   ⮕ 텍스트 기반 조언을 수신하여 정제  

###  4. **결과 표시**: 대화형 UI로 조언 내용 표시

📱 프론트엔드: 사용자 화면에 응답 출력
   
   └ 대화 형태로 시각화

   ⮕ 기존 채팅 인터페이스에 새로운 응답 추가

 <img src="https://github.com/user-attachments/assets/1b321119-8246-4a0f-a979-5fdc66650768" alt="AI 상담 결과" width="300"/>

###  5. **공유 기능**: 상담 결과를 익명 게시판에 공유 가능

📤  사용자는 상담 결과를 **익명 게시판**에 공유 가능  
   ⮕ 다른 사용자들과 고민을 나눌 수 있도록 연결됨

   <img src="https://github.com/user-attachments/assets/7183dd0b-abb9-4b5c-a118-5204ef460dc6" alt="상담 공유하기 버튼 클릭" width="300"/>

   <img src="https://github.com/user-attachments/assets/5f7a9064-1a31-4643-a06c-8a06348d7ddf" alt="상담 공유 게시글 작성 페이지" width="300"/>

   <img src="https://github.com/user-attachments/assets/1b32f4d5-5764-439d-bc52-e948b7514d52" alt="게시판으로 이동되어 업로드 된 것을 확인" width="400"/>



### 기술적 구현
- **Frontend**: React + Fetch API
- **Backend**: Spring Boot + OkHttp
- **AI API**: Together.ai (무료 tier 사용)
- **응답 시간**: 평균 2-3초

## 2. 🗺️ 데이트 장소 추천

### 기능 설명
- 카카오맵 API를 활용한 실시간 장소 검색
- AI 기반 블로그 검색을 통한 추천 장소 제공
- 데이트 코스 구성 및 공유 기능

### 검색 옵션
- **키워드 검색**: 지역명 + 카테고리 조합
- **카테고리 필터**: 카페, 음식점, 문화시설 등
- **거리 기반 검색**: 현재 위치 기준 주변 검색

### 추천 알고리즘
1. **기본 검색**: 카카오맵 API 직접 호출
2. **AI 추천**: 블로그 데이터 분석을 통한 인기 장소 추출
3. **복합 추천**: 두 방식을 결합한 최적 장소 제안

## 3. 📝 익명 게시판

### 기능 설명
- 연애 고민 공유를 위한 익명 커뮤니티
- 태그 기반 분류 시스템
- 실시간 검색 및 필터링

### 주요 특징
- **완전 익명**: 닉네임 자동 생성 (익명1, 익명2...)
- **태그 시스템**: #고민, #썸, #연애, #이별 등
- **댓글 기능**: 익명 댓글로 공감과 조언 제공
- **검색 기능**: 키워드 및 태그 기반 검색