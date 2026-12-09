# 현대제철 홈페이지 MVP 시안

빌드 없이 동작하는 한 페이지 시안입니다 (`index.html` 하나, Tailwind CSS·Pretendard CDN 사용).

## 파일 구성
| 파일 | 역할 |
|---|---|
| `index.html` | 페이지 본체. 문구·링크는 파일 상단 `SITE` 객체, 색상은 `:root` CSS 변수에서 수정 |
| `netlify.toml` | Netlify 배포 설정 (빌드 없음, 검색 노출 차단, 캐시, 404 처리) |
| `images/` | (선택) 실제 이미지를 넣을 폴더. `SITE` 객체의 `image: "images/파일명.jpg"`로 연결 |

## Netlify 배포 방법

### 방법 1. 드래그 앤 드롭 (가장 빠름, Git 불필요)
1. https://app.netlify.com/drop 접속 후 로그인
2. `hyundai-steel-mvp-netlify.zip` 파일(또는 압축을 푼 폴더)을 화면에 끌어다 놓기
3. 몇 초 뒤 `https://임의이름.netlify.app` 주소가 생성됨
4. 수정 후 다시 올릴 때: 사이트 → **Deploys** 탭 → 새 zip/폴더를 끌어다 놓기

### 방법 2. GitHub 저장소 연결 (push하면 자동 배포)
1. Netlify → **Add new site → Import an existing project → GitHub**
2. `hyundai-steel-mvp` 저장소 선택 (비공개 저장소라면 Netlify에 저장소 접근 권한 허용)
3. 설정은 `netlify.toml`이 자동으로 채움 → Build command 비움, Publish directory `.`
4. **Deploy** 클릭. 이후 `git push`할 때마다 자동으로 다시 배포됨

## 참고
- 시안 단계라 `netlify.toml`에 검색엔진 노출 차단(`X-Robots-Tag: noindex`)을 넣어 두었습니다. 정식 공개 시 해당 줄을 지우세요.
- 사이트 이름 변경: Netlify → Site configuration → **Change site name**
- 비밀번호로 보호하고 싶다면 Netlify 유료 플랜의 Password protection 기능을 사용하세요.
