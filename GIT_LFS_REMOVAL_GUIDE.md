# 🖼️ Git LFS 완전 제거 & 이미지 일반 업로드 가이드

> Shadow Land 프로젝트의 이미지 파일을 **Git LFS 없이** 일반 `git` 파일로 GitHub에 올리는 방법입니다.  
> Railway는 Git LFS를 지원하지 않기 때문에 이미지를 일반 바이너리로 추적해야 합니다.

---

## ✅ 현재 상태 확인

- `.gitattributes`에 `*.png binary` 등으로 설정되어 있음 → LFS 포인터 없이 일반 파일로 추적
- `.gitignore`에서 이미지 경로는 **주석 처리됨** → git에 포함됨

---

## 🔧 Step 1 — LFS가 설치되어 있다면 추적 해제

```bash
# 프로젝트 루트(shadowland/ 폴더 안)에서 실행

# 현재 LFS로 추적 중인 파일 확인
git lfs ls-files

# LFS 추적 규칙 모두 제거
git lfs untrack "*.png"
git lfs untrack "*.jpg"
git lfs untrack "*.jpeg"
git lfs untrack "*.gif"
git lfs untrack "*.webp"

# .gitattributes 재확인 (아래 내용만 있어야 함)
cat .gitattributes
```

`.gitattributes` 파일은 아래처럼 되어 있어야 합니다:

```
*.png binary
*.jpg binary
*.jpeg binary
*.gif binary
*.webp binary
```

---

## 🔧 Step 2 — LFS 포인터 파일을 실제 파일로 교체 (이미 LFS를 사용했던 경우)

LFS로 이미 커밋한 파일이 있다면 실제 파일 내용으로 교체해야 합니다:

```bash
# LFS 파일을 실제 내용으로 pull (인터넷 연결 필요)
git lfs pull

# 기존 LFS 트래킹 기록을 일반 git으로 마이그레이션
git lfs migrate export --include="*.png,*.jpg,*.jpeg,*.gif,*.webp" --everything

# 마이그레이션 후 force push (⚠️ 히스토리가 재작성됩니다)
git push --force --all
```

---

## 🔧 Step 3 — 이미지 파일을 일반 git으로 추가 & 커밋

```bash
cd shadowland   # 또는 프로젝트 루트로 이동

# 1. 이미지가 git에 포함되어 있는지 확인
git status public/images/

# 2. 모든 이미지 파일 스테이징
git add public/images/

# 3. 커밋
git commit -m "assets: add game images as regular git files (no LFS)"

# 4. GitHub에 push
git push origin main
```

---

## 🔧 Step 4 — 파일 크기 경고가 뜨는 경우

GitHub는 단일 파일 **50MB 초과 시 경고**, **100MB 초과 시 거부**합니다.  
현재 이미지들은 평균 1~2MB이므로 문제없습니다.

혹시 대용량 파일이 있다면:
```bash
# 파일 크기 확인
find public/images -name "*.png" -exec ls -lh {} \; | sort -k5 -rh | head -20
```

---

## 🔧 Step 5 — Railway 배포 확인

Railway는 GitHub 레포에서 직접 파일을 가져오므로  
이미지가 일반 git으로 올라가면 자동으로 서빙됩니다.

```bash
# 배포 후 이미지 경로 확인
# 예: https://your-app.railway.app/images/terrain_plains.png
```

---

## 📋 전체 명령어 요약 (처음부터 빠르게)

```bash
# shadowland 디렉토리에서 실행

# LFS 해제 (설치된 경우만)
git lfs untrack "*.png" "*.jpg" "*.jpeg" "*.gif" "*.webp"

# 이미지 추가 & 커밋
git add .gitattributes
git add public/images/
git commit -m "assets: migrate images from LFS to regular git"
git push origin main
```

---

## ⚠️ 주의사항

| 상황 | 해결책 |
|------|--------|
| `git push` 시 LFS 경고 뜸 | `git lfs uninstall` 후 재시도 |
| 이미지가 포인터 텍스트로 표시됨 | `git lfs pull` 후 `git lfs migrate export` |
| Railway에서 이미지 404 | `/public/images/` 경로와 코드 내 경로 일치 확인 |
| push 용량 초과 | 이미지를 Cloudinary/imgbb 등 CDN으로 이전 고려 |

---

## 🌐 대안: 이미지를 외부 CDN으로 이전 (선택사항)

이미지가 너무 많거나 크다면 **imgbb** 또는 **Cloudinary** 무료 플랜을 사용하고  
`assets.js`의 경로를 CDN URL로 변경하는 방법도 있습니다:

```javascript
// assets.js
const ASSETS = {
  terrain: {
    plains: 'https://i.ibb.co/xxxxx/terrain_plains.png',
    forest: 'https://i.ibb.co/yyyyy/terrain_forest.png',
    // ...
  }
};
```
