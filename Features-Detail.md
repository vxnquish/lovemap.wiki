## 🧩 주요 기능 상세

## 1. 🤖 AI 연애 상담

### 기능 설명
- 사용자의 연애 고민을 AI가 분석하여 맞춤형 조언 제공  
- Together.ai (Groq 기반) API를 활용한 자연어 처리  
- 채팅 인터페이스를 통한 직관적인 상담 경험  

<p align="center">
  <img src="https://github.com/user-attachments/assets/161cf5f9-1fb1-442f-82a3-08a57d78f723" alt="홈화면 ⮕ 연애상담 페이지" width="250"/>
  <img src="https://github.com/user-attachments/assets/0694d2e4-f74c-4de5-a922-bc2f1b4d9eee" alt="연애 상담 페이지" width="300"/>
</p>

---

### 상세 프로세스  

#### 1️⃣ 고민 입력
- 사용자가 연애 고민 입력 (예: `"고백하고 싶은데 타이밍을 못 잡겠어요"`)  
- "상담하기" 버튼 클릭  

<p align="center">
  <img src="https://github.com/user-attachments/assets/51b28e4e-7abb-4469-8c6c-0d5422018c1b" alt="연애 고민 입력 후 상담하기 버튼 클릭" width="300"/>
</p>

---

#### 2️⃣ AI 분석 및 조언 생성
- 입력값을 프론트엔드에서 `POST /api/ai/consult`로 JSON 직렬화 전송  
- 백엔드는 Together.ai (Groq 기반) API에 요청  
- AI가 자연어 분석 및 조언 생성  

<p align="center">
  <img src="https://github.com/user-attachments/assets/88454c30-6222-4dc0-b8cf-6dacc556f848" alt="AI 답변 생성중" width="300"/>
</p>

---

#### 3️⃣ 결과 표시
- 대화형 UI로 AI 조언 시각화  
- 기존 채팅 인터페이스에 응답 추가  

<p align="center">
  <img src="https://github.com/user-attachments/assets/1b321119-8246-4a0f-a979-5fdc66650768" alt="AI 상담 결과" width="300"/>
</p>

---

#### 4️⃣ 상담 결과 공유
- 상담 결과를 익명 게시판에 공유 가능  
- 제목, 내용 작성 + 태그 선택 → 공유  

<p align="center">
  <img src="https://github.com/user-attachments/assets/7183dd0b-abb9-4b5c-a118-5204ef460dc6" alt="상담 공유하기 버튼 클릭" width="300"/>
  <img src="https://github.com/user-attachments/assets/5f7a9064-1a31-4643-a06c-8a06348d7ddf" alt="상담 공유 게시글 작성 페이지" width="300"/>
  <img src="https://github.com/user-attachments/assets/1b32f4d5-5764-439d-bc52-e948b7514d52" alt="게시판으로 이동되어 업로드 된 것을 확인" width="400"/>
</p>

---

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

---

### 검색 옵션
- **키워드 검색**: 지역명 + 카테고리 조합 (예: `"중앙대 데이트", "전체"`)  
- **카테고리 필터**: 카페, 음식점, 문화시설 등  
- **거리 기반 검색**: 현재 위치 기준 주변 검색  

<p align="center">
  <img src="https://github.com/user-attachments/assets/858101fb-f629-459d-9ada-ac908a0d014c" alt="데이트 장소 검색하기" width="300"/><br/>
  <em>사용자가 키워드와 카테고리를 입력해 검색하는 화면</em>
</p>

---

### 추천 알고리즘

#### 1️⃣ 기본 검색: 카카오맵 API 직접 호출
- 사용자 입력 기반으로 카카오맵 API 호출
- React 카드 UI + 지도 마커 표시

<p align="center">
  <img src="https://github.com/user-attachments/assets/3a9736d9-c8ec-45c1-a499-29b9761da0eb" alt="카카오맵 결과 표시" width="400"/><br/>
  <em>카카오맵 검색 결과와 지도 표시 화면</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/6601273b-0a2e-4936-a3e0-9126a0a879e4" alt="검색 결과 리스트에서 희망 장소 선택" width="250"/>
  <img src="https://github.com/user-attachments/assets/b17815c2-4f48-4c5c-a5e8-d07294e8d21a" alt="지도에서 위치 확인 및 코스 공유, 선택 초기화 가능" width="400"/>
</p>

---

#### 2️⃣ AI 추천: 블로그 데이터 분석을 통한 인기 장소 추출

<p align="center">
  <img src="https://github.com/user-attachments/assets/1fcd6d90-89b7-4ff2-8ea2-d0ebd1df0e9d" alt="ai 장소 추천 결과" width="300"/><br/>
  <em>AI 기반 블로그 추천 장소 결과 화면</em>
</p>

---

#### 3️⃣ 복합 추천: 두 방식을 결합한 최적 장소 제안
- 기본 검색 + AI 추천 데이터를 합산하여 최적 코스 제공
- 코스 공유 시 게시판에 게시글 작성, 태그 선택 가능

<p align="center">
  <img src="https://github.com/user-attachments/assets/f9c8ee2d-03e2-4785-9be0-98fa8e0dd31b" alt="게시판에 공유하기 클릭시 뜨는 작성 창" width="250"/>
  <img src="https://github.com/user-attachments/assets/8cfb1801-0bdc-4b3f-b88c-87b4f295d3cf" alt="수정 후 태그 선택, 공유하기 버튼 클릭" width="250"/>
  <img src="https://github.com/user-attachments/assets/ae41ccd7-6aa7-4bbf-b6d9-c2b7f741c854" alt="클릭 후 뜨는 알림" width="300"/>
  <img src="https://github.com/user-attachments/assets/7301a5b7-87d0-481b-a86b-2722cfcd73c5" alt="게시찬에서 게시글 확인 가능" width="300"/>
</p>



## 3. 📝 익명 게시판

### 기능 설명
- 연애 고민 공유를 위한 익명 커뮤니티  
- 태그 기반 분류 시스템  
- 실시간 검색 및 필터링  

---

### 주요 특징

#### 1️⃣ 완전 익명: 닉네임 자동 생성
- 닉네임은 익명1, 익명2 등 자동 생성되며 사용자는 별도 설정 필요 없음  

---

#### 2️⃣ 태그 시스템: #고민, #썸, #연애, #이별 등
- 작성 시 다중 태그 선택 가능  
- 태그 기반 게시글 분류 + 검색 제공  

<p align="center">
  <img src="https://github.com/user-attachments/assets/63eaacbb-f203-42bb-80e7-640ade4197ea" alt="게시글 작성 태그 선택" width="300"/>
</p>

---

#### 3️⃣ 댓글 기능: 익명 댓글로 공감과 조언 제공
- 댓글 작성 시 닉네임 없이 익명으로 표시  
- 공감 및 조언 댓글 작성 가능  

<p align="center">
  <img src="https://github.com/user-attachments/assets/865bcaa1-dabd-4cd3-90aa-ff723256ee39" alt="익명 댓글 입력" width="250"/>
  <img src="https://github.com/user-attachments/assets/77b06967-c1be-47b9-9335-7602bdd8a166" alt="댓글 생성 확인" width="250"/>
</p>

---

#### 4️⃣ 검색 기능: 키워드 및 태그 기반 검색
- 상단 검색창으로 키워드 검색 (예: `"고백"`)  
- 태그 버튼 클릭 시 해당 태그 게시글 자동 필터링  

<p align="center">
  <img src="https://github.com/user-attachments/assets/92858c17-3a64-47fd-a513-20300c0e2891" alt="키워드 검색 결과" width="300"/>
  <img src="https://github.com/user-attachments/assets/75fb64bc-b537-43e9-b172-d140b05d5ae8" alt="태그 검색 결과" width="300"/>
</p>

---

### 작성 및 공유 흐름

#### 🖊️ 게시글 작성
- 작성 버튼 클릭 → 제목, 본문 작성 + 태그 선택  
- 등록 시 최신 글로 게시판에 표시  

<p align="center">
  <img src="https://github.com/user-attachments/assets/71d44a3d-90a4-4c70-b829-b9faf3ecde97" alt="게시판 메인 화면" width="400"/>
</p>

---

### 기술적 구현
- **Frontend**: React + fetch API  
- **Backend**: Spring Boot + Spring Data JPA + MySQL  
- **주요 API**
  - POST /api/posts: 게시글 작성
  - GET /api/posts?keyword=:keyword: 키워드 검색
  - POST /api/comments: 댓글 작성
