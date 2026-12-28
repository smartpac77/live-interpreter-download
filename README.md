# 실시간 통역 · Live Interpreter

[한국어](#한국어) · [English](#english)

## 한국어

설교자의 말을 바로 번역해 성도의 휴대폰에 자막으로 보여 주는 Windows 프로그램입니다. 성도는 앱을 설치할 필요 없이 QR 코드를 찍고 언어를 고르면 됩니다.

### 다운로드

**[최신 버전 받기](../../releases/latest)** 페이지에서 `LiveInterpreter-Setup-….exe`를 받아 실행하세요. 라이선스 키 없이 설치하고 쓸 수 있습니다.

### 무료판과 Pro

| | 무료판 | Pro |
|---|---|---|
| 동시에 통역하는 언어 | 1개 | 최대 7개 |
| 고를 수 있는 언어 | 40개 | 40개 |
| 사용 기한 | 없음 | 없음 |

한 언어로 충분한 교회는 무료판을 계속 쓰시면 됩니다. 여러 언어가 필요하면 [Pro 라이선스를 구매](https://payhip.com/b/O4HJF)한 뒤 Settings → Pro 라이선스에 키를 넣으세요. 다시 설치할 필요는 없습니다.

### 시작하기

1. 설치한 뒤 [Claude API 키](https://platform.claude.com/settings/keys)를 넣습니다.
2. [통역 시작]을 누르고, 처음 한 번 Chrome 창에서 마이크를 허용합니다.
3. 성도는 화면의 QR 코드를 찍습니다.

### 필요한 것

- Windows 10 이상(64비트), Google Chrome, 마이크, 인터넷 연결
- Claude API 키와 크레딧. **번역 비용은 쓴 만큼 Anthropic에 따로 내며**, 언어가 늘면 비용도 늘어납니다.
- ChatGPT, Gemini, Claude의 월 구독으로는 사용할 수 없습니다. 구독 중이어도 Claude API 키와 크레딧이 따로 필요합니다. (차후에 ChatGPT, Gemini도 추가할 예정입니다)

### 알아 두세요

- AI 번역이므로 틀리거나 빠지는 내용이 있을 수 있습니다. 처음 쓰는 언어는 예배 전에 그 언어를 아는 분과 시험해 보세요.
- 음성 인식은 Chrome을, 번역은 Claude API를 사용하므로 말한 내용이 해당 서비스로 전송됩니다. 설교 기록은 사용하는 PC에 저장됩니다.

## English

A Windows program that translates a speaker's words as they are spoken and shows them as captions on the phones of the congregation. No app is needed: people scan a QR code and choose their language.

### Download

Get `LiveInterpreter-Setup-….exe` from the **[latest release](../../releases/latest)** and run it. You can install and use it without a license key.

### Free and Pro

| | Free | Pro |
|---|---|---|
| Languages at the same time | 1 | Up to 7 |
| Languages to choose from | 40 | 40 |
| Time limit | None | None |

If one language is enough, keep using the free version. For more languages, [buy a Pro license](https://payhip.com/b/O4HJF) and enter the key in Settings → Pro license. You do not need to install anything again.

### Getting started

1. After installing, enter your [Claude API key](https://platform.claude.com/settings/keys).
2. Press [Start] and allow the microphone in the Chrome window the first time.
3. The audience scans the QR code on the screen.

### Requirements

- Windows 10 or later (64-bit), Google Chrome, a microphone and an internet connection
- A Claude API key with credit. **You pay Anthropic separately for what you use**, and more languages cost more.
- A ChatGPT, Gemini or Claude subscription does not work with this program. Even with a subscription you need a Claude API key and API credit. (Support for ChatGPT and Gemini is planned for a later version.)

### Please note

- This is AI translation. It can contain mistakes or leave something out. Before using a language in a service for the first time, try it with someone who knows it.
- Speech recognition uses Chrome and translation uses the Claude API, so what is said is sent to those services. Sermon records are stored on your PC.
