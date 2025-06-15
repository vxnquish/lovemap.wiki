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
  id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  content TEXT NOT NULL,
  created_at DATETIME NOT NULL
);

-- 태그 테이블
CREATE TABLE tags (
  id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  value VARCHAR(12) NOT NULL UNIQUE
);

-- 게시글-태그 연결 테이블
CREATE TABLE forum_tags (
  forum_content_id BIGINT NOT NULL,
  tag_id BIGINT NOT NULL,
  PRIMARY KEY (forum_content_id, tag_id),
  FOREIGN KEY (forum_content_id) REFERENCES forum_content(id),
  FOREIGN KEY (tag_id) REFERENCES tags(id)
);

INSERT INTO tags (id, value) VALUES
(1, '연애'),
(2, '이별'),
(3, '데이트'),
(4, '짝사랑'),
(5, '고민'),
(6, '썸'),
(7, '결혼');

-- 댓글 테이블
CREATE TABLE comment (
                         id BIGINT PRIMARY KEY AUTO_INCREMENT,
                         content TEXT NOT NULL,
                         anonymous_name VARCHAR(50),
                         created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
                         forum_content_id BIGINT
);
```

---

## ERD (Entity Relationship Diagram)
![image](https://github.com/user-attachments/assets/8dc0f417-d9ef-4da9-91dc-98a61bd9181c)



---