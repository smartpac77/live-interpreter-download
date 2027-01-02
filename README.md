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

1. 설치한 뒤 번역 AI를 하나 고르고 그 API 키를 넣습니다: [Claude](https://platform.claude.com/settings/keys), [ChatGPT](https://platform.openai.com/api-keys), [Gemini](https://aistudio.google.com/api-keys)
2. [통역 시작]을 누르고, 처음 한 번 Chrome 창에서 마이크를 허용합니다.
3. 성도는 화면의 QR 코드를 찍습니다. 임시 주소는 프로그램을 켤 때마다 새로 만들어지고 열리기까지 5~10분쯤 걸립니다. 준비되면 QR 코드가 나오니 예배 전에 미리 켜 두세요.

### 추가 용어집

필요한 분은 받아서 쓰세요. 2.3.5 이상에서 쓸 수 있습니다.

- **[콩글리쉬 용어집 모음](../../raw/main/glossaries/%EC%BD%A9%EA%B8%80%EB%A6%AC%EC%89%AC%20%EC%9A%A9%EC%96%B4%EC%A7%91%20%EB%AA%A8%EC%9D%8C.zip)**: 핸드폰, 컨닝, 플러팅처럼 영어와 다르게 쓰는 말
- **[생활속 일본어 용어집 모음](../../raw/main/glossaries/%EC%83%9D%ED%99%9C%EC%86%8D%20%EC%9D%BC%EB%B3%B8%EC%96%B4%20%EC%9A%A9%EC%96%B4%EC%A7%91%20%EB%AA%A8%EC%9D%8C.zip)**: 만땅, 이빠이, 노가다처럼 생활에서 쓰는 일본어

ZIP의 압축을 풀면 미국식, 영국식, 캐나다식, 호주식 파일이 있습니다. 용어집 창의 [용어집 가져오기…]에서 **하나만** 골라 넣으세요. AI로 만든 초안이며 원어민이 아직 확인하지 않았으니, 예배에 쓰기 전에 살펴봐 주세요.

### 필요한 것

- Windows 10 이상(64비트), Google Chrome, 마이크, 인터넷 연결
- Claude, ChatGPT, Gemini 중 하나의 API 키. **번역 비용은 쓴 만큼 그 회사에 따로 내며**, 언어가 늘면 비용도 늘어납니다.
- 월 구독은 없어도 됩니다. 구독 중이어도 API 키는 따로 만들어야 합니다. 일부 구독(Claude Max·Ultra·Team, ChatGPT Pro·Business, Google AI Pro·Ultra)에는 API에 쓸 수 있는 크레딧이 매달 들어 있습니다. 그 회사 사이트에서 연결하면 번역 비용으로 쓸 수 있습니다. 조건은 회사가 바꿀 수 있습니다.

### 알아 두세요

- AI 번역이므로 틀리거나 빠지는 내용이 있을 수 있습니다. 처음 쓰는 언어는 예배 전에 그 언어를 아는 분과 시험해 보세요.
- 음성 인식은 Chrome을, 번역은 고른 AI(Claude, ChatGPT, Gemini)의 API를 사용하므로 말한 내용이 해당 서비스로 전송됩니다. Gemini 무료 등급으로 보낸 내용은 Google이 서비스 개선에 쓸 수 있습니다. 설교 기록은 사용하는 PC에 저장됩니다.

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

1. After installing, choose a translation AI and enter its API key: [Claude](https://platform.claude.com/settings/keys), [ChatGPT](https://platform.openai.com/api-keys) or [Gemini](https://aistudio.google.com/api-keys)
2. Press [Start] and allow the microphone in the Chrome window the first time.
3. The audience scans the QR code on the screen. A new temporary address is created each time the program starts and takes about 5 to 10 minutes to open. The QR code appears when it is ready, so start the program well before the service.

### Extra glossaries

Optional, for version 2.3.5 or later. They help when the speaker uses Korean.

- **[Konglish glossary](../../raw/main/glossaries/%EC%BD%A9%EA%B8%80%EB%A6%AC%EC%89%AC%20%EC%9A%A9%EC%96%B4%EC%A7%91%20%EB%AA%A8%EC%9D%8C.zip)**: English-looking words that mean something else in Korean
- **[Everyday Japanese glossary](../../raw/main/glossaries/%EC%83%9D%ED%99%9C%EC%86%8D%20%EC%9D%BC%EB%B3%B8%EC%96%B4%20%EC%9A%A9%EC%96%B4%EC%A7%91%20%EB%AA%A8%EC%9D%8C.zip)**: Japanese words used in everyday Korean

Unzip the file. It holds an American (미국식), British (영국식), Canadian (캐나다식) and Australian (호주식) version. Import **only one** of them with [Import glossary…] in the glossary window. These are drafts made with AI and not yet reviewed by native speakers, so please look through them before a service.

### Requirements

- Windows 10 or later (64-bit), Google Chrome, a microphone and an internet connection
- An API key of Claude, ChatGPT or Gemini. **You pay that company separately for what you use**, and more languages cost more.
- You do not need a subscription. With one, you still have to create an API key. Some subscriptions (Claude Max, Ultra and Team, ChatGPT Pro and Business, Google AI Pro and Ultra) include monthly credit for the API. Link it on the website of that company and it can pay for the translation. The companies may change their conditions.

### Please note

- This is AI translation. It can contain mistakes or leave something out. Before using a language in a service for the first time, try it with someone who knows it.
- Speech recognition uses Chrome and translation uses the API of the AI you choose (Claude, ChatGPT or Gemini), so what is said is sent to those services. Google may use what is sent on the free tier of Gemini to improve its products. Sermon records are stored on your PC.
