# 코딩알려주는 누나 - 포트폴리오 웹사이트

![Portfolio Preview](화면%20캡처%202025-09-15%20224032.png)

> 열정적인 개발자이자 교육자로서, 코딩의 즐거움을 함께 나누고 싶습니다.

## 📋 프로젝트 개요

"코딩알려주는 누나"의 개인 포트폴리오 웹사이트입니다. 배달의 민족 베트남 프론트엔드 개발자와 호주국제은행 교육팀 강사 경험을 바탕으로 제작된 모던하고 반응형 웹사이트입니다.

## ✨ 주요 특징

- 🎨 **모던한 디자인**: Tailwind CSS를 활용한 세련된 UI/UX
- 📱 **완전 반응형**: 모바일, 태블릿, 데스크톱 모든 기기 지원
- ⚡ **인터랙티브**: 부드러운 애니메이션과 호버 효과
- 🚀 **빠른 로딩**: 최적화된 코드와 CDN 활용
- ♿ **접근성**: 키보드 네비게이션 및 스크린 리더 지원

## 🛠 기술 스택

### Frontend
- **HTML5**: 시맨틱 마크업
- **CSS3**: 커스텀 CSS + Tailwind CSS
- **JavaScript (ES6+)**: 바닐라 JavaScript
- **Tailwind CSS**: 유틸리티 퍼스트 CSS 프레임워크

### Libraries & Tools
- **Font Awesome**: 아이콘 라이브러리
- **Google Fonts**: 웹 폰트

## 📁 파일 구조

```
htmlcssjs/
├── index.html              # 메인 페이지
├── portfolio.html          # 포트폴리오 페이지
├── styles.css              # 커스텀 CSS 스타일
├── script.js               # JavaScript 기능
├── README.md               # 프로젝트 문서
└── 화면 캡처 2025-09-15 224032.png  # 프로젝트 스크린샷
```

## 🚀 설치 및 실행

### 1. 프로젝트 클론 또는 다운로드
```bash
# Git을 사용하는 경우
git clone [repository-url]
cd htmlcssjs

# 또는 ZIP 파일 다운로드 후 압축 해제
```

### 2. 웹 서버 실행
```bash
# Python을 사용하는 경우
python -m http.server 8000

# Node.js를 사용하는 경우
npx serve .

# 또는 Live Server 확장 프로그램 사용 (VS Code)
```

### 3. 브라우저에서 확인
```
http://localhost:8000
```

## 📄 페이지 구성

### 메인 페이지 (index.html)
- **Hero Section**: "스터디장은 누구인가?" 소개
- **About Section**: 개인 소개 및 특징
- **Experience Section**: 배달의 민족, 호주국제은행 경력
- **Contact Section**: 연락처 및 메시지 폼

### 포트폴리오 페이지 (portfolio.html)
- **Skills Section**: 기술 스택 및 숙련도
- **Projects Section**: 주요 프로젝트 소개
- **Contact CTA**: 프로젝트 협업 제안

## 🎯 주요 기능

### 인터랙티브 요소
- ✨ **타이핑 애니메이션**: 메인 타이틀 타이핑 효과
- 🎭 **페이드인 애니메이션**: 스크롤 시 섹션별 등장 효과
- 🎨 **호버 효과**: 카드 및 버튼 호버 애니메이션
- 📱 **모바일 메뉴**: 반응형 네비게이션
- 🌊 **리플 효과**: 버튼 클릭 시 물결 효과

### 반응형 디자인
- 📱 **Mobile First**: 모바일 우선 설계
- 💻 **Breakpoints**: 640px, 768px, 1024px, 1280px
- 🎯 **Flexible Grid**: CSS Grid와 Flexbox 활용

### 접근성
- ⌨️ **키보드 네비게이션**: Tab 키로 모든 요소 접근 가능
- 🎯 **Focus States**: 포커스 상태 시각적 표시
- 📖 **시맨틱 HTML**: 의미있는 HTML 태그 사용

## 🎨 디자인 시스템

### 색상 팔레트
```css
--pink-maroon: #8B1538    /* 메인 컬러 */
--soft-pink: #F8E8EA      /* 배경 컬러 */
--pink-700: #B91C5C       /* 호버 컬러 */
--pink-100: #FCE7F3       /* 라이트 컬러 */
```

### 타이포그래피
- **제목**: Inter, -apple-system, BlinkMacSystemFont
- **본문**: Inter, sans-serif
- **크기**: 14px ~ 72px (반응형)

### 간격 시스템
- **기본 단위**: 4px (0.25rem)
- **간격**: 4px, 8px, 12px, 16px, 24px, 32px, 48px, 64px

## 🔧 커스터마이징

### 색상 변경
`styles.css` 파일에서 CSS 변수 수정:
```css
:root {
    --pink-maroon: #your-color;
    --soft-pink: #your-bg-color;
}
```

### 콘텐츠 수정
- **개인 정보**: `index.html`의 Hero Section 수정
- **경력 정보**: `index.html`의 Experience Section 수정
- **프로젝트**: `portfolio.html`의 Projects Section 수정

### 스타일 수정
- **전역 스타일**: `styles.css` 수정
- **컴포넌트 스타일**: 각 섹션별 CSS 클래스 수정

## 📱 브라우저 지원

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ 모바일 브라우저 (iOS Safari, Chrome Mobile)

## 🚀 성능 최적화

- **이미지 최적화**: WebP 형식 사용 권장
- **CSS 최적화**: Tailwind CSS의 PurgeCSS 활용
- **JavaScript 최적화**: ES6+ 모던 문법 사용
- **CDN 활용**: Font Awesome, Google Fonts CDN 사용

## 📞 연락처

- **이메일**: coding.nuna@example.com
- **GitHub**: github.com/coding-nuna
- **LinkedIn**: linkedin.com/in/coding-nuna

## 📄 라이선스

이 프로젝트는 개인 포트폴리오 목적으로 제작되었습니다.

## 🤝 기여하기

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 변경 로그

### v1.0.0 (2024-01-15)
- ✨ 초기 포트폴리오 웹사이트 릴리스
- 🎨 Tailwind CSS 기반 디자인 시스템 구축
- 📱 완전 반응형 레이아웃 구현
- ⚡ 인터랙티브 애니메이션 추가
- 📄 포트폴리오 페이지 추가

## 🙏 감사의 말

- Tailwind CSS 팀에게 감사드립니다
- Font Awesome 팀에게 감사드립니다
- 모든 오픈소스 기여자들에게 감사드립니다

---

**코딩알려주는 누나**와 함께 즐거운 코딩 여행을 시작해보세요! 🚀
