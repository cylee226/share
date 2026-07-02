# 수행평가 나눔터

중·고등학교 정보 교사가 성취기준별로 수행평가를 공유하는 웹앱입니다.
(Firebase Auth 구글 로그인 + Cloud Firestore, 2022 개정 정보과 성취기준)

## 파일 구성
- `index.html` : 메인 앱 (로그인·필터·목록·등록·상세, 푸터 약관/방침 모달)
- `standards.js` : 2022 개정 정보과 성취기준 데이터
- `docs.js` : 이용약관·개인정보처리방침 (푸터 모달에 표시되는 내용)
- `개인정보처리방침.md` / `이용약관.md` : 문서 원본(md)
- `firebase-config.js` : Firebase 설정 (share-84f0d)
- `firestore.rules` : Firestore 보안 규칙

## 실행 (로컬)
ES 모듈을 쓰므로 파일 더블클릭이 아니라 로컬 서버로 여세요.
```
python -m http.server 5500
# http://localhost:5500 접속
```

## Firebase 콘솔 설정 (필수)
1. Authentication → Sign-in method → **Google** 사용 설정
2. Authentication → 설정 → **승인된 도메인**에 접속 주소 추가
   (localhost, cylee226.github.io 등)
3. Firestore Database 생성 후 `firestore.rules` 내용 붙여넣고 게시

## 푸터
- 하단 링크: **이용약관 | 개인정보처리방침** (클릭 시 모달)
- 표시: **소속학교: 송례중학교 | 이름: 이채영**
