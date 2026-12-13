# 개발 및 유지보수

사용 방법은 [README](README.md)를 참고한다. 이 문서는 패키징 구조, 런타임
동작과 설계 결정, 배포물 갱신 방법을 정리한다.

## 빌드 및 확인

저장소 디렉터리에서 실행한다.

```console
$ nix flake check
$ nix build .
$ nix build .#soop-grid
```

두 패키지는 빌드 시 Bash 구문 검사와 ShellCheck를 실행한다. 그리드 패키지는
`tests/socket-status.py`에서 실제 프로세스와 임의 TCP 포트를 사용해 전용
prefix·소켓 소유권 판정, 다른 prefix 및 무관한 리스너 제외를 검사한다. 런타임 변경 시에는
`nix run .`으로 실행하고, 창을 닫은 뒤 그리드 프로세스가 종료되는지 확인한다.
그리드 상태는 `nix run .#soop-grid -- --status`로 확인할 수 있다.

실제 방송의 1080p 재생 여부는 방송 상태, 지역 정책, 최신 플레이어와 벤더
서비스 응답에 영향을 받으므로 빌드 과정에서 자동 시험하지 않는다.

flake는 비자유 SOOP 바이너리를 사용하므로 내부 nixpkgs import에
`allowUnfree = true`를 명시한다. 다른 flake에서 overlay를 적용하거나 패키지를
직접 다시 구성하면 그 nixpkgs 인스턴스에도 비자유 패키지 허용 설정이 필요하다.
overlay 자체는 소비자의 설정을 변경하지 않는다.

## 패키징과 원본 스크립트

`flake.nix`의 `overlays.default`는 `final: prev:` 형태로 `soop-grid`와
`soop`을 제공한다. 두 패키지는 `final.callPackage`로 구성하고, 통합 앱에는
`soopGrid = final.soop-grid`를 전달한다. 따라서 소비자의 의존성 재정의가
반영되며, 후속 overlay에서 `soop-grid`를 재정의하면 통합 앱과 그
`soop.grid` 속성도 해당 패키지를 참조한다.
내부 nixpkgs import에도 같은 overlay를 적용하며, 기존 `packages`와 `apps`는
그 패키지를 참조한다. 기본 패키지와 기본 실행 앱은 계속 `soop`이다.

`package.nix`는 그리드의 바이너리·런타임·아이콘을, `webapp.nix`는 Chromium
앱과 확장을 패키징한다. 두 패키지는 Bash 원본을 설치하고 Nix의 shebang 교정,
`makeShellWrapper`의 런타임 `PATH`·상수 주입, `makeDesktopItem`과
`copyDesktopItems`의 데스크톱 항목 생성을 사용한다. 빌드 시 원본에
`bash -n`과 ShellCheck 검사를 실행한다.

원본을 `bash soop.sh` 또는 `bash soop-grid.sh`로 직접 실행하려면 런타임
명령을 `PATH`에 제공하고 다음 환경변수를 설정해야 한다.

| 원본 | 필수 환경변수 |
|---|---|
| `soop.sh` | `SOOP_GRID_BIN`: 그리드 실행 파일의 절대 경로, `SOOP_CHROMIUM_BIN`: Chromium 실행 파일의 절대 경로, `SOOP_EXTENSION_DIR`: 확장 디렉터리 |
| `soop-grid.sh` | `SOOP_GRID_PAYLOAD_DIR`: 그리드 배포 파일 디렉터리, `SOOP_GRID_SEED_VERSION`: 런처·스트리머 버전 및 고정 배포물 해시 |

필요한 런타임 도구는 통합 앱의 경우 coreutils·util-linux·jq, 그리드는
coreutils·util-linux·iproute2·Xvfb·Wine이다. 필수 환경변수가 없거나 비어 있으면
상태 파일 생성이나 프로세스 실행 전에 오류로 종료한다. `--help`는 이 변수
없이도 사용할 수 있다. 패키지 wrapper는 이 값을 고정하며 외부 환경변수를
덮어쓰므로 사용자 설정용 옵션이 아니다.

## 그리드 구성과 수명주기

기본 앱은 공식 `SOOPLiveLauncher.exe`를 전용 Wine prefix에서 실행한다.
`/proc`의 실행 인자와 `WINEPREFIX`가 일치하는 런처 프로세스를 찾고,
`ss -ltnp`에서 그 프로세스가 소유한 localhost 리스닝 소켓으로 준비 및 실행
상태를 판정한다. 다른 prefix나 무관한 리스너는 상태 판정에서 제외한다.
스트리머의 `ports.json`은 재생 작업자 포트이므로 사용하지 않는다.
서비스가 사라지면 60초 유예 후 종료하고 Wine과 Xvfb를 정리한다.
감지한 포트와 종료 원인은 `agent.log`에 기록한다.

통합 앱은 단일 인스턴스다. `soop`이 실행 중일 때 다시 실행해도 새 창이나 새
그리드를 만들지 않는다.

```text
soop 실행
  -> 전용 Wine prefix에서 그리드 실행
  -> 런처가 소유한 localhost 리스닝 소켓 준비 확인
  -> Chromium 앱 창 실행
  -> Chromium 창 종료
  -> SOOPLiveLauncher, SOOPLiveViewer, wineserver 종료
  -> 런처 소켓 닫힘
```

Chromium에는 background mode를 끄는 옵션을 적용한다. wrapper는 Chromium과
그리드를 자식 프로세스로 감시하며, 창을 닫거나 wrapper가 종료되면 전용
`wineserver`가 끝날 때까지 기다린다. Linux 자동 시작 항목이나 systemd
서비스는 만들지 않으므로 앱이 닫힌 뒤 상시 SOOP 데몬은 남지 않는다.

wrapper는 Chromium을 시작하기 전에 `www.sooplive.com`과
`play.sooplive.com`의 localhost 접근 권한을 전용 프로필에 허용한다. 따라서
SOOP 그리드 감지에 필요한 브라우저 권한 팝업을 별도로 처리하지 않아도 된다.

통합 앱은 로컬 Chromium 확장을 함께 로드한다. SOOP 페이지에서 일반 클릭이나
`window.open()`이 새 창을 요청하면 현재 앱 창에서 이동하며, 사용자가 보조 키와
함께 클릭한 경우와 다운로드, URL 없는 팝업은 원래 동작을 유지한다. 극장 모드처럼
페이지가 `Ctrl+W`를 가로채는 상황에서도 Chromium의 창 닫기 동작을 유지한다.

`soop-grid`도 foreground supervisor로 동작한다. 터미널의 `Ctrl-C`, 데스크톱
세션 종료 또는 `soop-grid --stop`으로 wrapper가 끝나면 해당 Wine 프로세스를
모두 정리한다. Wine은 전용 가상 디스플레이에서 실행되므로 스트리머의 내부
창이나 트레이 아이콘은 데스크톱에 표시되지 않는다. 통합 앱과 그리드 전용 앱은
동시에 실행할 수 없다.

## 저장 위치

런타임 프로세스는 모두 종료하지만 로그인과 설치를 매번 반복하지 않도록 다음
파일은 디스크에 유지한다.

- Chromium 프로필과 로그인 쿠키: `$XDG_DATA_HOME/soop/chromium/`
- Wine prefix와 고정 배포물 복사본: `$XDG_DATA_HOME/soop/grid/`
- Chromium 캐시: `$XDG_CACHE_HOME/soop/chromium/`
- 그리드 로그: `$XDG_STATE_HOME/soop/grid/agent.log`
- 단일 인스턴스 lock: `$XDG_RUNTIME_DIR/soop/`

XDG 변수가 없으면 `~/.local/share`, `~/.cache`, `~/.local/state` 아래를
사용한다. 공식 안정 채널 실행 파일은 빌드 시 원본 URL에서
받아 Nix store에 고정한 뒤, 최초 실행 때 쓰기 가능한 그리드 데이터 디렉터리로
복사한다. Nix store 내부에는 런타임 데이터를 쓰지 않는다.

실행 전 패키지 소유 파일을 Nix store의 고정 배포물과 비교해 변경된 파일을
복원한다. 버전 문자열이 같아도 파일이 다르면 복원하며 초기화 식별자에도
배포물 해시를 포함한다. 기존 Wine prefix와 Chromium 로그인은 유지한다.
런처와 스트리머의 자동 업데이트를 차단하기 위해 앱 디렉터리에 `config.json`
(`{}`)을 배치하고 그 디렉터리에서 실행한다. 업데이트는 Nix 패키지 갱신으로
적용한다. 두 실행 파일의 PE import는 Windows 기본 DLL만 참조하므로 이전
VC71 런타임과 런처 DLL은 패키지에 포함하지 않는다.

업데이트 차단의 실제 동작은 런처·스트리머에서 업데이트 확인을 유발한 뒤
바이너리 해시 및 버전을 비교해 검증해야 한다. 신규 설치와 자동 갱신된 기존
설치에서 시작·상태·종료를 확인하고 실제 고화질 방송을 10분 이상 재생한 뒤,
창 닫기 및 `--stop` 이후 프로세스·소켓·잠금 정리를 확인한다.

## 배포물과 버전 갱신

2026-10-01에 확인한 공식 설치 프로그램은 다음과 같다.

- URL: `https://creatorup.sooplive.com/SOOPStreamer_installer.exe`
- 설치 프로그램 버전: `1.0.0.1`
- SHA-256: `sha256-KA/yXxdcZitMVA7PQKDM8/nLsazBqWguQiPvqsTkp/0=`
- 무인 설치 인자: `/S` (대소문자 구분)

이 설치 프로그램은 현재 파일을 다시 내려받는 부트스트랩이므로 flake에서는
사용하지 않는다. 안정 채널 URL에서 압축 파일을 직접 내려받아 고정한다.
런처 1.0.2.0은 재생 에이전트로 `SOOPLiveViewer.exe`를 찾는다.
2026-12-13에 확인한 `SOOPFileList.xml`에는 기존 `SOOPStreamer.exe.gz`가
남아 있고 새 뷰어는 빠져 있었다. 아래 버전은 실행 파일의 PE 메타데이터에서
확인했고, SHA-256은 내려받은 압축 파일을 기준으로 계산했다. 같은 버전이
재배포될 수 있으므로 버전과 해시를 함께 확인한다.

| 파일 | 버전 | 압축 파일 SHA-256 SRI |
|---|---|---|
| `SOOPLiveLauncher.exe.gz` | `1.0.2.0` | `sha256-YwbtaKFRGzSJV7co3wTi/hlidZSs/+CUx2UsTh8b9v8=` |
| `SOOPLiveViewer.exe.gz` | `2.3.40.0` | `sha256-MhnsYZJbaj3k4zwkkrO1l8Lg9H4buedsdudayngiMs8=` |

라이선스와 제거 프로그램도 `package.nix`의 해시로 고정한다. 앱 아이콘은
새 런처의 `IDI_ICON1` 리소스에서 추출한다.

버전을 갱신하려면 XML의 파일 목록을 확인하고 `package.nix`의 버전과 해시를
바꾼다. XML의 `H`는 압축 해제된 파일의 해시이므로 Nix 소스 해시로 바로 쓸 수
없다. 각 `.gz` URL에 다음 명령을 실행해 출력되는 SRI 해시를 사용한다.

```console
$ nix store prefetch-file --json \
    https://creatorup.sooplive.com/SOOP/SOOPLiveLauncher.exe.gz
```

## 런타임 확인 기록 (2026-10-10)

- Bash 구문 검사, ShellCheck, 소켓 소유권 회귀 테스트, `nix flake check`와
  두 패키지 빌드를 통과했다.
- 새 Wine prefix와 기존 자동 갱신된 설치에서 시작·상태·종료를 확인했다.
  실제 런처의 `26737` localhost 소켓을 감지했고, 무관한 프로세스와 다른
  prefix의 리스너를 정상 서비스로 판정하지 않았다.
- PE 버전을 유지한 채 런처·스트리머 파일을 변경해도 실행 전 고정 배포물로
  복원됐다. 격리한 설치에서 스트리머 파일을 잠시 치우고 세 번 업데이트
  검사를 유발했을 때 `config.json`이 있으면 다운로드되지 않았다. 이 파일을
  제거한 대조 시험에서는 스트리머가 다시 다운로드됐다.
- 공개 방송을 1920×1080으로 601초 동안 감시했다. 영상 시간이 계속 증가했고
  창이 유지됐으며 런처·스트리머의 SHA-256은 고정 배포물과 일치했다.
- 창 닫기, 부모 종료, `--stop` 이후 Wine·Xvfb·준비 파일이 정리되고 잠금이
  해제됐다. 실제 런처를 종료했을 때 살아 있는 스트리머를 정상 서비스로
  오인하지 않았으며, 60초 유예 후 남은 프로세스·소켓·잠금을 정리했다.
  유예는 검사 횟수가 아닌 `/proc/uptime`의 경과 시간으로 계산한다.
