# KodiakX's Scrcpy Windows GUI

**Smart Mirroring, Simple Control. | 스마트한 미러링, 간편한 제어.**

![Platform: Windows](https://img.shields.io/badge/Platform-Windows-0078D4)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Status: Prototype](https://img.shields.io/badge/Status-Prototype-orange)

[English](#english) · [한국어](#한국어) · [License / 라이선스](#license--라이선스)

## English

An independent, unofficial Windows graphical control panel for [scrcpy](https://github.com/Genymobile/scrcpy), developed by **KodiakX | URZ-Studio**. It is designed to make Android screen mirroring and device control more convenient without modifying the original scrcpy application.

### Development status

This repository is being prepared for its initial public release. A local Windows BAT/PowerShell prototype exists, but the public launcher has not been uploaded yet. Hardware compatibility and end-to-end testing are pending.

### Intended features

| Feature | Description |
| --- | --- |
| Automatic audio routing | Prefer an active Windows default playback device; otherwise use Android audio output. |
| Manual audio routing | Choose PC or Android output manually. |
| Screen-off mirroring | Turn off the physical Android display while keeping the PC mirror active. |
| Display controls | Turn the device display on or off and wake the lock screen. |
| Screen-off on exit | Request that the Android display turn off when mirroring ends normally. |
| Connection controls | Start or stop mirroring and inspect local execution logs. |
| Portable launcher | A Windows BAT/PowerShell prototype with a graphical control panel. |

### Requirements

- Windows with Windows PowerShell and .NET Windows Forms.
- A compatible Android device with USB debugging enabled and the computer authorized by the user.
- An official Windows build of scrcpy, including ADB. The local prototype was designed around scrcpy 5.0.1; other versions and compatibility have not been verified.
- Audio forwarding requires a compatible Android version and device configuration.

### Getting started

1. Download scrcpy from its [official releases](https://github.com/Genymobile/scrcpy/releases).
2. Extract it to a local folder and connect your Android device via USB.
3. Enable USB debugging and approve the authorization prompt on your device.
4. Follow the launcher instructions once the public version is available.

### Limitations

Automatic audio changes may restart the mirroring session. Android's own routing determines which connected earphones or speakers are used in device-audio mode. An active Windows audio endpoint does not guarantee audible playback. Device screen-off on exit cannot be guaranteed if the cable is abruptly disconnected. Existing PIN, pattern or password authentication is still required; no security bypass is provided.

## 한국어

**KodiakX | URZ-Studio**가 개발하는 [scrcpy](https://github.com/Genymobile/scrcpy)용 독립적인 비공식 Windows GUI 제어 프로그램입니다. 원본 scrcpy를 수정하지 않고 안드로이드 미러링과 기기 제어를 더욱 편리하게 이용할 수 있도록 개발합니다.

### 개발 상태

현재 최초 공개 버전을 준비하고 있습니다. 로컬 Windows BAT/PowerShell 프로토타입이 존재하지만 공개용 실행 파일은 아직 업로드되지 않았으며, 실제 기기 호환성과 전체 기능 테스트가 필요합니다.

### 구현 목표

| 기능 | 설명 |
| --- | --- |
| 자동 오디오 전환 | Windows 기본 출력 장치가 활성화되어 있으면 PC 우선, 없으면 안드로이드에서 출력합니다. |
| 수동 오디오 전환 | PC 또는 스마트폰 출력 방식을 직접 선택합니다. |
| 화면 OFF 미러링 | 스마트폰의 물리적인 화면을 끄고 PC 미러링을 유지합니다. |
| 화면 제어 | 기기 화면 켜기·끄기 및 잠금 화면 깨우기를 제공합니다. |
| 종료 시 화면 끄기 | 정상적으로 미러링을 종료할 때 기기 화면 끄기를 요청합니다. |
| 연결 관리 | 미러링 연결·종료 및 로컬 실행 로그 확인 기능을 제공합니다. |
| 무설치 실행 | BAT/PowerShell 기반 Windows GUI 프로토타입입니다. |

### 사용 환경

- Windows, Windows PowerShell 및 .NET Windows Forms.
- USB 디버깅이 활성화되어 있고 PC 연결을 승인한 호환 안드로이드 기기.
- ADB가 포함된 공식 Windows용 scrcpy. 로컬 프로토타입은 scrcpy 5.0.1을 대상으로 설계되었으며 다른 버전과의 호환성은 검증하지 않았습니다.
- 오디오 전달에는 호환되는 안드로이드 버전 및 기기 설정이 필요합니다.

### 사용 방법

1. [공식 scrcpy 릴리스](https://github.com/Genymobile/scrcpy/releases)에서 Windows용 파일을 다운로드합니다.
2. 압축을 해제하고 USB 케이블로 안드로이드 기기를 연결합니다.
3. USB 디버깅을 활성화하고 기기에서 연결을 승인합니다.
4. 공개용 실행 파일이 제공되면 해당 버전의 실행 안내를 따릅니다.

### 제한 사항

자동 오디오 전환 시 미러링이 재연결될 수 있습니다. 스마트폰 출력 모드의 이어폰·스피커 선택은 안드로이드 자체 설정에 따릅니다. Windows에 활성 출력 장치가 있어도 실제 소리가 재생된다는 보장은 없습니다. USB 케이블을 갑자기 분리하면 종료 시 화면 끄기가 보장되지 않습니다. PIN·패턴·비밀번호 등 기존 잠금 인증은 그대로 필요하며 보안 우회 기능을 제공하지 않습니다.

## License / 라이선스

- **This project / 본 프로젝트:** [MIT License](LICENSE) — Copyright (c) 2026 KodiakX.
- **Original scrcpy / 원본 scrcpy:** [Apache License 2.0](licenses/scrcpy-APACHE-2.0.txt). See [Third-party notices / 외부 소프트웨어 고지](THIRD-PARTY-NOTICES.md).

The MIT license applies to this project's original code and documentation, not to scrcpy or other separately licensed components. This is not an official Genymobile project and is not affiliated with or endorsed by the scrcpy maintainers.

MIT 라이선스는 본 프로젝트의 자체 코드와 문서에 적용되며, scrcpy 및 별도 라이선스가 적용되는 구성요소에는 적용되지 않습니다. 본 프로젝트는 Genymobile의 공식 프로젝트가 아니며 scrcpy 유지관리자의 제휴 또는 보증을 받는 프로젝트가 아닙니다.

**Developed by KodiakX | [URZ-Studio](https://github.com/URZ-Studio)**
