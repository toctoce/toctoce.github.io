---
title: "CI/CD 도입하기"
date: 2026-08-13 21:29:14 +0900
categories: ["Project"]
tags: ["ci/cd","github actions","docker","docker compose","ghcr"]
permalink: "/posts/project-ci-cd-도입하기/"
---
## 0. 기존 배포 방식

변경사항이 있을 때 배포 서버에 접속해서 아래 명령어를 입력하여 배포하였다.

```bash
git pull
docker compose up -d --build
```

## 1. CI
CI는 코드를 GitHub에 올릴 때마다 자동으로 코드가 정상인지 검사하는 과정이야.
CI는 Continuous Integration, 즉 지속적 통합이라는 뜻이야.

`.github/workflows/ci.yml` 파일을 추가한다.

push하고 Action 탭에 들어가면 아래와 같이 뜬다.
![img.png](/assets/img/posts/project-ci-cd-%EB%8F%84%EC%9E%85%ED%95%98%EA%B8%B0/img.png)
진행중
![img_2.png](/assets/img/posts/project-ci-cd-%EB%8F%84%EC%9E%85%ED%95%98%EA%B8%B0/img_2.png)
완료

![img_3.png](/assets/img/posts/project-ci-cd-%EB%8F%84%EC%9E%85%ED%95%98%EA%B8%B0/img_3.png)
상세에 들어가보면 내가 설정한 워크플로우를 순차적으로 실행한 것을 확인할 수 있다.

## 2. CD
CD는 Continuous Deployment, 즉 지속적 배포야.
지금은 EC2에 접속해서 수동으로 실행하지?
```bash
git pull
docker compose up -d --build
```
CD를 구축하면 GitHub Actions가 자동으로 다음과 비슷한 작업을 수행해.
```bash
docker compose pull
docker compose up -d
curl https://algorithm.zzanggyu.com/api/health
```

### 1) GHCR 구성

```
ghcr.io/toctoce/ps-platform-backend
ghcr.io/toctoce/ps-platform-web
ghcr.io/toctoce/ps-platform-judge-worker
```
### 2) Compose 파일 변경

```
ps-backend:
  build:
    context: ../backend
  image: ps-backend:latest
```
```
ps-backend:
  image: ghcr.io/toctoce/ps-platform-backend:${IMAGE_TAG:-latest}
```

### 3) EC2 접속 정보 등록

```
Settings
→ Secrets and variables
→ Actions
```
