---
title: Docker 이미지 빌드가 느릴 때 — 빌드 컨텍스트와 파일 권한
---

# Docker 이미지 빌드가 느릴 때 — 빌드 컨텍스트와 파일 권한

> **검증 상태: 실제 운영 사례 기반 안내.** 2026년 12월 11일 머스타드의 Mastodon 4.7.8 / Ruby 4.0.10 소스 빌드 실험(BUILD-001)을 일반화했습니다. 아래 실습은 개념 설명용 예제이며 별도로 실행 검증한 것은 아닙니다. 실제 운영 이미지의 검증은 해당 환경에서 수행해야 합니다.

이 문서는 이미지를 직접 빌드하는 사람을 위한 선택 자료입니다. 공식 이미지를 내려받아 Docker Compose로 실행하는 경우에는 이 최적화가 필수 작업이 아닙니다. 처음 설치 중이라면 [Docker Compose 이해하기](../getting-started/04-docker-compose.md)부터 읽으세요.

**빌드가 느리다고 해서 서버가 느리거나 Docker가 고장 난 것은 아닙니다.** 먼저 어느 단계에서 시간이 소비되는지 확인하고, 필요 없는 작업을 줄이는 것이 목표입니다.

## 1. 빌드 컨텍스트란 무엇인가요?

Dockerfile은 이미지를 만드는 방법을 적은 문서입니다. 예를 들어 아래 명령은 현재 디렉터리를 빌드 컨텍스트로 지정합니다.

```bash
docker build -t example:local .
```

맨 끝의 점(`.`)이 중요합니다. Dockerfile의 위치와 빌드 컨텍스트의 위치가 항상 같지는 않습니다. `COPY . /app/`은 컨텍스트 안에서 제외되지 않은 파일을 이미지의 /app/ 아래로 복사할 수 있습니다.

| 이름 | 하는 일 |
| --- | --- |
| `.gitignore` | 아직 추적되지 않는 파일을 Git에서 무시하도록 지정 |
| `.dockerignore` | 빌드 컨텍스트에서 제외할 경로 지정 |
| `Dockerfile` | 이미지에 복사할 파일과 실행할 빌드 명령 정의 |

Git에서 무시되는 개발 캐시도 Docker에서는 별도의 제외 규칙이 없으면 복사 대상이 될 수 있습니다. 빌드에 필요 없는 테스트 결과, 임시 파일, 로컬 의존성, 비밀 설정 등을 포함하지 않도록 확인하세요. Dockerfile별 제외 파일이 있으면 그 규칙이 루트의 제외 파일보다 우선할 수 있습니다. 실제 빌드 명령의 컨텍스트 위치와 대상 Dockerfile을 먼저 확인하세요.

```text
프로젝트 디렉터리
  ├─ 소스와 필요한 설정 ────┐
  ├─ 개발용 캐시 ── 제외   │
  └─ 테스트 결과 ── 제외   │
                            ↓
                   빌드 컨텍스트
                            ↓ COPY / RUN
                        새 이미지
```

제외 규칙을 추가해도 로컬 파일은 삭제되지 않습니다. 반면 이전에 빌드한 이미지에 이미 포함된 파일은 규칙을 추가하는 것만으로 없어지지 않습니다.

## 2. 먼저 느린 단계를 찾으세요

운영 컨테이너를 재시작하거나 Docker 캐시를 지우기 전에 로그를 확보합니다. 아래 예시는 Bash에서 실행하는 **별도 실험용 빌드**입니다. 프로젝트에 맞는 빌드 인자와 플랫폼을 사용하고, 운영 이미지와 겹치지 않는 새 태그를 정하세요. 실제 운영 호스트에서는 자원 경합과 여유 공간도 고려하세요.

```bash
(
  set -euo pipefail
  tag="local-build-test:before-$(date +%Y%m%d-%H%M%S)"
  logdir="$(mktemp -d /tmp/docker-build-test.XXXXXX)"
  time docker build --progress=plain -t "$tag" . 2>&1 | tee "$logdir/build-before.log"
  echo "BUILD_LOG=$logdir/build-before.log"
  docker image inspect "$tag" --format 'ID={{.Id}} SIZE={{.Size}}'
  docker image history "$tag"
)
```

위 예시는 로그를 /tmp 아래 별도 디렉터리에 저장하고 전체 경과 시간을 터미널에 출력합니다. /tmp 아래 로그 디렉터리가 실제 빌드 컨텍스트 밖인지 확인하세요. 비교 실험의 로그는 컨텍스트에 섞이지 않게 보존합니다. 기존 운영 환경에 연결하거나 이미지를 배포하는 명령은 아닙니다.

| 로그에서 오래 걸리는 단계 | 먼저 살펴볼 것 |
| --- | --- |
| load build context / COPY | 컨텍스트의 파일 수와 용량, 제외 규칙 |
| 패키지 설치 | 네트워크, 의존성, 잠금 파일, 빌드 캐시 |
| 컴파일 / assets:precompile | CPU, 메모리, 컴파일 범위 |
| chown / chmod | 재귀 명령 대상의 파일 수, 기존 소유권 |
| exporting / loading image | 이미지 크기, 디스크 입출력, 이미지 저장 방식 |

진행 로그의 DONE은 해당 단계의 소요 시간을 보여줍니다. CACHED는 빌드 캐시가 재사용되었음을 뜻합니다. BuildKit은 일부 단계를 병렬로 실행할 수 있으므로 모든 단계의 시간을 더해서 전체 빌드 시간이라고 쓰지 마세요.

한 RUN 명령 안에 여러 작업이 있다면 실험 브랜치에서 개별 명령에 `time`을 붙여 측정할 수 있습니다. 명령 자체의 실행 시간과 BuildKit의 레이어 처리 시간은 다를 수 있습니다.

## 3. 불필요한 파일이 섞였는지 확인하세요

다음은 Linux의 GNU 도구를 가정한 읽기 전용 확인입니다. 프로젝트 루트에서 실행하세요. tmp는 이번 Mastodon 사례의 후보 경로이지 모든 프로젝트에서 제외할 경로는 아닙니다.

```bash
git status --short
git ls-files -- tmp
git check-ignore -v tmp/ || true
test ! -f .dockerignore || cat .dockerignore
test ! -f Dockerfile.dockerignore || cat Dockerfile.dockerignore

if [ -d tmp ]; then
  du -sh tmp
  du -h --max-depth=2 tmp | sort -hr | head -n 20
  find tmp -type f | wc -l
fi

grep -nE '^(FROM|COPY|ADD|USER)|chown|chmod|/tmp|bootsnap' Dockerfile
```

Git 추적 파일이 없더라도 빌드에 필요하지 않다는 뜻은 아닙니다. Dockerfile의 COPY/ADD, 테스트 타깃, 생성 스크립트 및 빌드 문서에서 해당 경로를 사용하는지 확인하세요. 비밀 설정이나 파일 목록을 공개 로그에 그대로 올리지 마세요.

## 4. 안전하게 제외하고 권한 변경 범위를 줄이세요

확인 결과 해당 임시 디렉터리가 빌드 입력으로 필요하지 않다면 기존 제외 규칙을 보존하면서 다음과 같이 추가할 수 있습니다.

```dockerignore
tmp
```

이 규칙은 이번 사례의 프로젝트 루트 컨텍스트를 전제로 합니다. 필요한 파일까지 무조건 제외하지 마세요. 여러 빌드 타깃에 동일한 규칙이 적용된다면 각각의 요구사항을 확인해야 합니다. 비밀값은 이미지에 복사하는 대신 적절한 빌드 시크릿 기능을 사용하세요.

이미지는 여러 파일시스템 변경 레이어로 구성됩니다. 하위 레이어 파일의 소유권을 바꾸면 저장 방식에 따라 파일 복사가 발생할 수 있습니다. 특히 수만 개의 파일에 대한 `chown -R`은 큰 비용이 될 수 있습니다. 나중 레이어에서 파일을 삭제한다고 이전 레이어의 저장 비용이 자동으로 사라지는 것은 아닙니다.

필요한 파일에 한해 COPY의 소유권 지정 기능을 검토하거나, 쓰기 디렉터리를 먼저 준비하고 실행 사용자로 생성 작업을 수행할 수 있습니다. 앱 소스 전체를 쓰기 가능하게 변경할 필요는 없습니다. 아래는 구조를 설명하기 위한 예시이며 기존 Mastodon Dockerfile을 통째로 대체하는 명령이 아닙니다.

```dockerfile
# app 사용자가 이미 생성된 Linux 이미지라고 가정
RUN mkdir -p /app/tmp && chown app:app /app/tmp
USER app
# 이후 사전 컴파일 등 필요한 생성 작업 실행
```

실제 BUILD-001은 런타임 사용자 전환 전 필요한 디렉터리의 소유권을 설정하고, 전환 후 Bootsnap 캐시를 생성하도록 바꿨습니다. 소유권 변경을 모두 없애거나 Bootsnap을 비활성화하지 않았습니다. 재귀 변경 대상에서 불필요한 기존 파일을 제외하는 것이 결정적이었습니다.

## 5. 작은 실습으로 제외 규칙 이해하기 (선택)

Docker가 설치된 개발 PC 또는 실험 VM에서만 수행하세요. 운영 프로젝트와 독립된 임시 디렉터리를 생성합니다. 아래 이미지는 설명을 위한 예제이며 인터넷에서 Alpine 기반 이미지를 내려받을 수 있어야 합니다.

```bash
(
  set -euo pipefail
  work="$(mktemp -d)"
  cd "$work"
  mkdir tmp
  printf 'hello\n' > app.txt
  printf 'local-only cache\n' > tmp/cache.txt
  cat > Dockerfile <<'DOCKER'
FROM alpine:3.22
WORKDIR /app
COPY . .
DOCKER

  tag="docker-context-demo:$(date +%Y%m%d-%H%M%S)"
  docker build --progress=plain -t "$tag-before" .
  printf 'tmp\n' > .dockerignore
  docker build --progress=plain -t "$tag-after" .

  docker run --rm --network none "$tag-before" sh -c 'test -f /app/tmp/cache.txt'
  docker run --rm --network none "$tag-after" sh -c 'test -f /app/app.txt && test ! -e /app/tmp/cache.txt'
  test -f tmp/cache.txt
  echo "CONTEXT_EXCLUSION_OK"
  echo "실습 디렉터리: $work"
)
```

성공하면 첫 이미지에는 로컬 캐시 파일이 있고 두 번째에는 없으며, 호스트의 원본 파일은 남아 있음을 확인할 수 있습니다. 실습 이미지와 임시 디렉터리는 그대로 보존됩니다. 이 작은 예제로 실제 Mastodon의 성능 개선율을 재현할 수 있는 것은 아닙니다.

## 6. 실제 사례: 29분 36초에서 6분 11초로

머스타드에서는 빌드 마지막 단계가 반복적으로 느렸습니다. 처음에는 Bootsnap의 사전 컴파일 비용을 의심했지만, 명령을 나눠 측정한 뒤 기존 임시 파일에 대한 재귀적 소유권 변경이 시간을 대부분 소비한다는 것을 확인했습니다.

로컬 tmp 디렉터리에는 234MiB, 일반 파일 36,976개가 있었습니다. Bootsnap, RuboCop, RSpec 등의 산출물이 포함돼 있었고 Git으로 추적하는 파일은 없었지만 Docker 제외 규칙에는 빠져 있었습니다. 사전 컴파일 단계에서 tmp를 지우더라도 최종 이미지가 소스 전체를 독립적으로 다시 복사하고 있었습니다.

| 실험 | 변경 | 관측된 전체 시간 |
| --- | --- | ---: |
| 1 | Bootsnap과 소유권 변경 레이어 통합 | 1,776초 |
| 2 | 사전 소유권 설정, 실행 사용자로 Bootsnap 생성 | 1,776초 |
| 3 | 실험 2 유지, 제외 규칙에 tmp 추가 | 371초 |

| 측정 지표 | 개선 전 | 개선 후 |
| --- | ---: | ---: |
| 재귀적 소유권 변경 명령 (실험 2 → 3) | 1,599.245초 | 0.001초 |
| Bootsnap 사전 컴파일 (실험 2 → 3) | 2.475초 | 6.333초 |
| 이미지 크기 (기존 운영 이미지 → 실험 3) | 1,145.4MB | 812.2MB |

빌드 시간은 실험 2 대비 79.1% 단축됐고 이미지 크기는 기존 운영 이미지 대비 29.1% 감소했습니다. 크기는 Docker가 보고한 바이트 값을 십진 MB로 환산한 값입니다. 캐시를 활용한 순차 실험이므로 모든 환경에 적용되는 성능 보장이나 통제된 반복 측정 평균은 아닙니다.

실험 1은 용량을 줄였지만 시간 병목을 해소하지 못했습니다. 실험 2는 시간을 줄이지 못했지만 원인을 좁혔습니다. 실험 3에서 기존 임시 파일을 제외하자 병목이 사라졌습니다. **효과 없는 실험도 다음 가설을 세우는 증거가 될 수 있습니다.**

상세 수치, 패치 및 검증 범위: [BUILD-001 운영 사례 — mastodon-lab](https://github.com/thanksstevenkim/mastodon-lab/blob/main/operations/docker-build-optimization-2026-12-11.md).

## 7. 빨라졌다고 바로 운영에 배포하지 마세요

변경 전후 비교에는 가능한 한 같은 소스, 기반 이미지, 플랫폼, 빌드 옵션, 캐시 조건을 사용합니다. 로그와 이미지 태그를 각각 보존하세요. 성능 비교를 위해 운영 호스트의 캐시를 무조건 삭제할 필요는 없습니다.

다음은 실험용 Mastodon 이미지에 대한 최소 격리 검사 예시입니다. IMAGE에 직접 빌드한 별도 태그를 지정합니다. 현재 운영 컨테이너에 접속하는 명령이 아닙니다.

```bash
IMAGE=local-build-test:after

docker run --rm --network none \
  --entrypoint /bin/sh "$IMAGE" -ec '
    cd /opt/mastodon
    id
    test -w tmp
    test -w tmp/cache
    test -w public/system
    test -s public/packs/.vite/manifest.json
  '
```

이 예시는 사례의 Mastodon 버전에 맞춘 것입니다. 다른 버전에서는 경로와 실행 사용자를 확인하고, 필요한 캐시와 에셋의 위치를 조정하세요. 검사 결과만으로 전체 Rails 기동이나 실제 서비스 통신을 보장할 수 없습니다.

최종적으로 다음을 확인합니다.

- 기존 이미지와 롤백 자원이 보존됐는가?
- 실행 사용자의 UID/GID 및 필요한 디렉터리 쓰기 권한이 올바른가?
- 필요 없는 개발 산출물은 제외되고 필요한 런타임 캐시와 에셋은 남았는가?
- 버전, 의존성, 사용자 정의 기능의 파일 및 미디어 처리 도구가 보존됐는가?
- 실제 배포 후 Web, Sidekiq, Streaming, 검색·미디어·연합 기능을 확인할 계획이 있는가?

BUILD-001에서는 격리 검증과 로컬 소스 커밋까지 완료했고, 운영 이미지 교체는 다음 업그레이드까지 보류했습니다. 격리 검사와 실제 배포 검사를 구분하세요.

## 8. 먼저 하지 않아야 할 일

- 원인을 찾기 전에 전체 이미지와 빌드 캐시를 삭제하지 않습니다.
- DB나 미디어 볼륨을 삭제하거나 Docker 저장 드라이버를 변경하지 않습니다.
- 권한 오류를 숨기기 위해 모든 파일에 777 권한을 부여하지 않습니다.
- 캐시가 원인처럼 보인다고 런타임 최적화 기능을 무조건 끄지 않습니다.

측정 → 가설 → 제한된 변경 → 비교 → 기능 검증의 순서를 기억하세요. 문제를 해결하는 데 필요한 범위만 바꾸는 것이 운영 안정성에 도움이 됩니다.

## 관련 자료

- [Mastodon 업그레이드 체크리스트](../operations/upgrade-checklist.md)
- [서버 운영에서 자주 혼동하는 장애](known-failures.md)
- [Docker 공식 문서: 빌드 컨텍스트](https://docs.docker.com/build/concepts/context/)
- [Docker 공식 문서: 빌드 캐시 최적화](https://docs.docker.com/build/cache/optimize/)
- [Docker 공식 문서: Dockerfile 명령](https://docs.docker.com/reference/dockerfile/)
- [Docker 공식 문서: OverlayFS 저장 드라이버](https://docs.docker.com/engine/storage/drivers/overlayfs-driver/)
