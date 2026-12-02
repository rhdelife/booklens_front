# BookLens

읽은 책과 읽은 시간을 기록하고, 다음에 읽을 책을 추천받는 독서 관리 웹 서비스예요.

[서비스 열기](https://booklens-front.vercel.app) · [백엔드 저장소](https://github.com/rhdelife/booklens_back)

![BookLens 홈 화면](docs/home.png)

## 할 수 있는 일

- **내 서재**: 책을 검색해 담고, 읽은 페이지와 진행률을 기록해요.
- **독서 시간 기록**: 시작과 끝을 눌러 읽은 시간을 재고, 끝낼 때 마지막 페이지를 적어요.
- **독서 달력**: 날짜를 누르면 그날 읽은 기록을 볼 수 있어요.
- **독서 성향 배지**: 쌓인 기록을 바탕으로 '지식 수집가', '감성 소설러' 같은 성향을 보여 줘요.
- **AI 도서 추천**: 책 제목과 좋아하는 장르를 넣으면 추천 도서와 이유를 알려 줘요.
- **커뮤니티**: 완독한 책의 후기를 올리고 좋아요와 댓글을 남겨요.
- **읽기 환경**: 백색소음과 다크 모드를 지원해요.

![AI 도서 추천 화면](docs/recommend.png)

## 구성

| 영역 | 사용한 것 |
|---|---|
| 화면 | React 19, Vite, React Router, Tailwind CSS |
| 서버 | Express, TypeScript, Prisma, PostgreSQL ([booklens_back](https://github.com/rhdelife/booklens_back)) |
| 외부 API | Google Books API, OpenAI API |
| 로그인 | 이메일, Google OAuth |
| 배포 | Vercel, Render |

## 실행하기

```bash
npm install
npm run dev
```

루트에 `.env.local`을 만들고 값을 채워 주세요.

```env
VITE_API_BASE_URL=http://localhost:3000/api
VITE_GOOGLE_BOOKS_API_KEY=your_google_books_api_key
```

서버도 로컬에서 띄우려면 [백엔드 README](https://github.com/rhdelife/booklens_back#readme)를 참고하세요.

## 폴더

```text
src/
  pages/       홈, 서재, 커뮤니티, 추천, 로그인 화면
  components/  달력, 독서 시작·종료 창, 배지 등
  contexts/    로그인, 다크 모드, 백색소음 상태
  services/    백엔드 API 호출
  utils/       독서 기록과 성향 계산
```
