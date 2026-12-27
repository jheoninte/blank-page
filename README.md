# 空白奇譚 〜生なる走馬燈〜 (Blank Page ~Endless Tales~) Official IP Portal

- **GitHub Repository**: https://github.com/jheoninte/blank-page
- **Custom Domain**: https://blank-page.comino.app

## 1. GitHub 저장소 푸시 (macOS 터미널)
압축을 해제한 폴더에서 실행합니다:

```bash
git init -b main
git add .
git commit -m "feat: Blank Page (Kuuhaku Kitan) official IP portal"
git remote add origin https://github.com/jheoninte/blank-page.git
git push -u origin main
```

푸시 후 저장소 **Settings → Pages → Build and deployment → Source**를 **GitHub Actions**로 설정하면 `.github/workflows/pages.yml`이 자동 배포됩니다.

## 2. Cloudflare DNS 설정 (`comino.app`)
Cloudflare 대시보드 → `comino.app` → **DNS → Records → Add record**에서 아래 CNAME 레코드를 추가합니다:
- **Type**: `CNAME`
- **Name**: `blank-page`
- **Target**: `jheoninte.github.io`
- **Proxy status**: **DNS only (회색 구름)** — GitHub Pages SSL 인증서 발급을 위해 먼저 끄고, HTTPS 발급 완료 후 필요 시 Proxied(주황 구름)로 전환합니다.

## 3. GitHub Pages 커스텀 도메인 확정
1. GitHub 저장소 **Settings → Pages → Custom domain**에 `blank-page.comino.app` 입력 후 **Save**
2. DNS Check 통과 후 **Enforce HTTPS** 체크
