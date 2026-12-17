# Homedroid: 서랍 속 안드로이드 폰을 홈 서버로

**[English](README.md) | 한국어 | [العربية](README.ar.md) | [繁體中文（台灣）](README.zh-TW.md)**

[![Release](https://img.shields.io/github/v/release/sudiptacmd/homedroid?include_prereleases&label=release&color=2ea043)](https://github.com/sudiptacmd/homedroid/releases)
[![Build](https://img.shields.io/github/actions/workflow/status/sudiptacmd/homedroid/build.yml?branch=main)](https://github.com/sudiptacmd/homedroid/actions/workflows/build.yml)
[![GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-3ddc84)](LICENSE)
![Android 8+](https://img.shields.io/badge/Android-8%2B-3ddc84)
![No root](https://img.shields.io/badge/root-not%20needed-00e5ff)

**[웹사이트](https://homedroid.seltiv.com/) · [영상 안내](https://homedroid.seltiv.com/guides/) · [1.3.0 다운로드](https://github.com/sudiptacmd/homedroid/releases/tag/v1.3.0) · [데스크톱 동반 앱](#homedroid-desktop) · [피드백](https://github.com/sudiptacmd/homedroid/issues/new/choose)**

서랍에 둔 휴대폰에도 CPU, 카메라, Wi-Fi, 저장공간이 남아 있어요. **Homedroid는 그 안드로이드 폰을 직접 운영하는 홈 서버로 바꿔요.** Jellyfin, USB·microSD NAS, 사진 백업, 웹 앱, 로컬 AI, 홈 자동화를 한 APK로 설치한 뒤 서버를 켜고 웹 대시보드를 열면 돼요. **루트도 Termux도 필요 없어요.**

**0.9.6**부터는 책상 위에서도 쓸모가 있어요. 대기 화면 시계, MacroPads 버튼, Homedroid Desktop을 통한 무선 웹캠이 들어 있어요. Sudipta Goswami가 만든 자유 소프트웨어예요.

전체 모듈 목록, 메모리 표, 보안 설명은 [영어 README](README.md)가 기준이에요. 이 문서는 설치와 한국어 범위를 적어요.

## 이런 분에게

- **컴퓨터를 하루 종일 켜 두지 않는 개인 파일 서버.** 문서, 사진, 백업을 집 안 네트워크에서 열어요.
- **남는 안드로이드 폰.** 파일 공유, Jellyfin, 사진 백업을 맡길 수 있어요.
- **작은 팀의 가벼운 내부 도구.** 사무실 네트워크의 브라우저로 여는 웹 앱과 대시보드.

## 한국어로 나오는 곳

휴대폰 앱은 처음 설치하면 영어예요. **설정 → 언어**에서 **한국어**를 고르거나 **시스템 기본값**으로 휴대폰 언어를 따라요.

한국어로 된 화면은 개요, 설정, 하단 내비게이션, 앱 잠금, 그리고 앱 라이브러리의 일부 설명이에요. 웹 대시보드의 공통 문구(로그인, 메뉴, 개요, 설정, 파일, 네트워크, 배포, 메일, 백업, 포트 포워딩 등)와 직접 공유(Direct Share)는 브라우저 언어가 한국어일 때 한국어예요.

아직 영어인 곳도 있어요. 웹사이트, Dock 모드 본문, 앱 라이브러리의 대부분 설명, 일부 모듈 카드와 루트·배터리 보호·IR 기능 전용 문구, 로그와 진단 보고서예요. 홈 화면 위젯 이름은 앱 언어가 아니라 휴대폰 시스템 언어를 따라요. 범위와 규칙은 [docs/i18n.md](docs/i18n.md)에 있어요.

## 다운로드

배포된 설치 파일은 **1.3.0**이에요. Android 8.0 이상이 필요해요. Android 7 이하에서는 “There was a problem parsing the package”가 나오는데, 파일이 깨진 것이 아니라 휴대폰이 너무 오래됐기 때문이에요. 최근 폰은 ARM64를 고르세요. Immich, Home Assistant, Jellyfin, 로컬 llama.cpp는 64비트가 필요하고, llama.cpp는 Android 10 이상도 필요해요.

| 휴대폰 | APK |
| --- | --- |
| 대부분의 64비트 ARM | [homedroid-1.3.0-arm64-v8a.apk](https://github.com/sudiptacmd/homedroid/releases/download/v1.3.0/homedroid-1.3.0-arm64-v8a.apk) |
| 오래된 32비트 ARM | [homedroid-1.3.0-armeabi-v7a.apk](https://github.com/sudiptacmd/homedroid/releases/download/v1.3.0/homedroid-1.3.0-armeabi-v7a.apk) |
| x86_64 에뮬레이터 / 호환 Chromebook | [homedroid-1.3.0-x86_64.apk](https://github.com/sudiptacmd/homedroid/releases/download/v1.3.0/homedroid-1.3.0-x86_64.apk) |
| 잘 모르겠을 때. 용량이 더 큼 | [homedroid-1.3.0-universal.apk](https://github.com/sudiptacmd/homedroid/releases/download/v1.3.0/homedroid-1.3.0-universal.apk) |

휴대폰에서 APK를 열고 브라우저나 파일 관리자의 설치를 허용하거나, 컴퓨터에서 다음을 실행하세요.

```sh
adb install homedroid-1.3.0-arm64-v8a.apk
```

[SHA256SUMS](https://github.com/sudiptacmd/homedroid/releases/download/v1.3.0/SHA256SUMS)와 대조하세요. 같은 서명으로 올린 정식 버전은 이전 정식 버전 위에 설치되고 앱과 데이터를 유지해요.

**Homedroid 업데이트:** 대시보드 → 설정 → 앱 업데이트. Android가 휴대폰에서 확인을 물을 수 있어요. **설치한 서버 앱 업데이트:** 앱 또는 모듈의 업데이트 버튼.

### Homedroid Desktop

동반 앱은 별도의 언어 런타임이 없는 작은 Rust 프로그램이에요. 압축을 풀고 `homedroid-desktop`(Windows는 `homedroid-desktop.exe`)을 실행하세요. 인자가 없으면 `http://127.0.0.1:8891`에 로컬 제어 페이지가 열려요.

| 컴퓨터 | 다운로드 |
| --- | --- |
| Linux x86_64 | [homedroid-desktop-v1.3.0-linux-x86_64.tar.gz](https://github.com/sudiptacmd/homedroid/releases/download/v1.3.0/homedroid-desktop-v1.3.0-linux-x86_64.tar.gz) |
| Linux ARM64 | [homedroid-desktop-v1.3.0-linux-aarch64.tar.gz](https://github.com/sudiptacmd/homedroid/releases/download/v1.3.0/homedroid-desktop-v1.3.0-linux-aarch64.tar.gz) |
| Windows x86_64 | [homedroid-desktop-v1.3.0-windows-x86_64.zip](https://github.com/sudiptacmd/homedroid/releases/download/v1.3.0/homedroid-desktop-v1.3.0-windows-x86_64.zip) |
| macOS Intel과 Apple Silicon | [homedroid-desktop-v1.3.0-macos-universal.tar.gz](https://github.com/sudiptacmd/homedroid/releases/download/v1.3.0/homedroid-desktop-v1.3.0-macos-universal.tar.gz) |

[모든 릴리스](https://github.com/sudiptacmd/homedroid/releases) · [데스크톱 설정과 권한](desktop/README.md) · [데스크톱 프로토콜](docs/desktop-protocol.md)

## 시작하기

1. APK를 설치하고 Homedroid를 여세요.
2. **서버 시작**을 누르고 대시보드 주소를 복사하세요. 예: `http://192.168.1.20:8800`. 비밀번호는 **대시보드 로그인**에 있어요.
3. 백그라운드 실행을 허용하세요. **설정 → 배터리 설정 → 허용**. 삼성 폰은 절전 예외 앱에 Homedroid를 넣으세요. Android 12 이상의 프로세스 제한 안내는 앱이 알려 줘요.
4. 같은 신뢰 네트워크의 브라우저에서 그 주소를 열거나, 휴대폰에서 **대시보드 열기**를 누르고 필요한 모듈을 설치하세요.
5. SSH를 쓰려면 **설정 → SSH 공개 키**에 공개 키(`~/.ssh/id_ed25519.pub`)를 넣으세요.
6. 휴대폰이 통풍되게 두세요. 제조사 충전 제한이 있으면 쓰세요. 부풀거나 손상된 배터리는 쓰지 마세요.

```sh
ssh -p 8022 <phone-ip>                     # 셸. `alpine`을 입력하면 Alpine Linux
sftp -P 8022 <phone-ip>                    # 파일. 웹사이트는 www/에 두세요
ssh -p 8022 <phone-ip> torrent 'magnet:?…' # Media/Downloads로 받기
ssh -p 8022 <phone-ip> torrent list        # 진행 상태
```

집 밖에서 접속하려면 **Tailscale**을 켜고 로그인하거나, 서비스의 로컬 포트로 가는 **Cloudflare Tunnel**을 설정하세요. 둘 다 공유기에 포트를 열지 않아도 CGNAT 뒤에서 동작해요. 랜의 직접 주소는 HTTP예요. 신뢰하는 네트워크나 암호화된 터널을 쓰세요.

## 휴대폰에서 돌아가는 것

대시보드는 8800, SSH와 SFTP는 8022, 웹 호스팅(Caddy)은 8080이에요. Jellyfin, Immich, qBittorrent, Home Assistant, 로컬 AI, AdGuard Home, 메일, Minecraft, n8n처럼 켜고 끄는 모듈이 더 있어요. 끈 서비스는 계속 돌지 않아요. 포그라운드 서비스가 켠 프로세스를 감시하고, 실패하면 간격을 두고 다시 시작해요. 부팅 시 시작은 선택이에요.

모듈별 포트, 메모리, CPU는 [영어 README의 표](README.md#what-runs-on-the-phone)를 보세요. 대략 3GB RAM이면 파일 서버, Jellyfin, qBittorrent와 작은 서비스 몇 개가 무난하고, Immich나 로컬 AI는 6GB 이상을 권해요.

## 요구 사항과 한계

- Android 8.0 이상. 64비트 폰을 권해요.
- Linux 앱은 proot로 돌아요. 패키지 설치와 데이터베이스처럼 시스템 호출이 많은 작업은 오버헤드가 있어요. 완전한 Linux 하드웨어 접근을 대신하지는 않아요.
- 대시보드의 랜 주소(`8800`)는 HTTP예요. 밖에서 접속할 때는 Tailscale HTTPS나 Cloudflare Tunnel을 쓰고, 그 포트를 공개 인터넷에 열지 마세요.
- 루트 기능은 선택이고 기본값은 꺼짐이에요. Homedroid는 폰을 루팅하지 않아요.

## 빌드

JDK 17 이상, Go 1.23 이상, NDK r27 이상이 있는 Android SDK가 필요해요.

```sh
tools/setup-dev.sh --ndk --go
source tools/dev.sh
native/build-all.sh
./gradlew assembleRelease
adb install app/build/outputs/apk/release/app-arm64-v8a-release.apk
```

## 기여와 라이선스

휴대폰에서 써 보고 어떤 일이 있었는지 알려 주는 것이 가장 큰 기여예요. 기종, Android 버전, 진단 보고서(대시보드 → 설정 → 진단)를 넣어 주세요. 비밀번호, 키, 토큰, 공인 IP, 이메일, 기기 ID는 빠지지만, 공유하기 전에 직접 읽어 보세요.

Homedroid와 Homedroid Desktop은 GNU General Public License v3.0 자유 소프트웨어예요. 포함한 구성 요소는 각자의 라이선스를 가져요. [THIRD_PARTY.md](THIRD_PARTY.md)를 보세요.
