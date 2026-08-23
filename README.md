# AION2 INFO — Vercel 운영판

## 1. GitHub
이 폴더 전체를 GitHub 새 저장소에 업로드합니다.

## 2. Vercel
Vercel에서 GitHub 저장소를 Import합니다.

Environment Variables:
DATABASE_URL=PostgreSQL 연결 문자열
NEXT_PUBLIC_SITE_URL=https://사용할도메인
PLAYNC_API_KEY=사용하는 경우 입력

## 3. PostgreSQL
DB를 만든 뒤 DATABASE_URL을 Vercel에 등록합니다.
배포 전에 로컬에서:
npm install
npx prisma generate
npx prisma db push
npm run build

## 4. 도메인
Vercel 프로젝트 Settings > Domains에서 도메인을 추가하고,
도메인 DNS에서 Vercel이 안내하는 값을 설정합니다.

## 주의
PlayNC API의 이용조건과 호출 제한을 확인하고 허용되는 범위에서 사용하세요.
이 프로젝트는 타 사이트 DB를 복제하지 않습니다.
