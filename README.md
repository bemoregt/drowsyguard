# DrowsyGuard

맥북·아이맥 카메라로 실시간 졸음(눈 감김)을 감지해서 Force Touch 트랙패드를 강하게 진동시켜
깨워주는 아주 작은 macOS 앱입니다. 트랙패드가 없는 Mac에서는 알림음으로 대신합니다.

## 설치

```bash
brew install --cask bemoregt/tap/drowsyguard
```

(Apple Silicon / Intel 모두 지원하는 유니버설 빌드입니다.)

## 실행

```bash
open -a DrowsyGuard
```

## 랜딩 페이지

https://bemoregt.github.io/drowsyguard/

## 기능

- Vision 프레임워크로 눈 개폐 비율(EAR)을 실시간 측정, 일정 시간 이상 눈이 감기면 졸음으로 판정
- 짧은 눈 깜빡임은 무시 (오탐 방지)
- Force Touch 트랙패드 모터를 정격 최대 세기로 직접 구동 — 공개 API보다 훨씬 강한 진동
- 트랙패드가 없는 Mac(아이맥, Mac mini/Studio/Pro 등)은 자동으로 알림음으로 대체
- 민감도 / 졸음 판정 시간 조절, 본인 눈에 맞춘 보정 가능
- 카메라 영상은 기기 밖으로 전송되지 않음 (완전 로컬 처리)

## License

MIT
