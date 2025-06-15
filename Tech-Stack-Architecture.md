# 🛠️ 기술 스택 및 아키텍처

## 📊 시스템 아키텍처
<img width="640" alt="Screenshot 2025-06-16 at 12 02 13 AM" src="https://github.com/user-attachments/assets/8e91255a-530b-44a1-a0e5-12b0cecbc726" />


## 🎨 Frontend 기술 스택

### Core Technologies
- **React 18.2**: 컴포넌트 기반 UI 라이브러리
- **Vite 5.0**: 빠른 빌드 도구 및 개발 서버
- **React Router 6**: SPA 라우팅 관리

### 상태 관리
- **useState, useEffect**: React Hooks 활용
- **Context API**: 전역 상태 관리 (필요시)

### 스타일링
- **CSS Modules**: 컴포넌트별 스타일 격리
- **Flexbox & Grid**: 반응형 레이아웃 구성

## ⚙️ Backend 기술 스택

### Core Technologies
- **Java 17**: LTS 버전 사용
- **Spring Boot 3.x**: 웹 애플리케이션 프레임워크
- **Spring Data JPA**: ORM 및 데이터 접근 계층

### API 통신
- **RESTful API**: 표준 HTTP 메서드 활용
- **OkHttp**: 외부 API 호출용 HTTP 클라이언트
- **Gson**: JSON 파싱 라이브러리

## 💾 Database 설계

### 주요 테이블 구조

```sql
-- 게시글 테이블
CREATE TABLE forum_content (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- 태그 테이블
CREATE TABLE tags (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL
);

-- 게시글-태그 연결 테이블
CREATE TABLE forum_tags (
    forum_id BIGINT,
    tag_id BIGINT,
    PRIMARY KEY (forum_id, tag_id),
    FOREIGN KEY (forum_id) REFERENCES forum_content(id),
    FOREIGN KEY (tag_id) REFERENCES tags(id)
);

-- 댓글 테이블
CREATE TABLE comments (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    forum_content_id BIGINT,
    content TEXT NOT NULL,
    anonymous_name VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (forum_content_id) REFERENCES forum_content(id)
);
```

---

## ERD (Entity Relationship Diagram)
<img width="316" alt="Screenshot 2025-06-16 at 12 05 04 AM" src="https://github.com/user-attachments/assets/307ec3bb-9b70-481d-ae7d-1af2063bbd51" />


---