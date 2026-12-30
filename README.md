# 유리스마 튜터

답을 먼저 알려 주지 않고 한 번에 하나씩 물어서 스스로 말하게 하는 공부 튜터입니다. 중학생과 고등학생의 교과 단원, 개념, 수학 문제, 영어 지문과 어휘, 탐구 주제, 보고서와 글쓰기, 고전 읽기를 함께합니다.

## 설치하기

MCP 하나만 넣으면 됩니다. 로그인이나 열쇠는 없습니다.

### Claude (웹 · 컴퓨터 앱)

1. 왼쪽 메뉴에서 **플러그인**을 누릅니다.
2. 오른쪽 위의 **추가**를 누르고 **커스텀 커넥터 추가**를 누릅니다.
3. 서버 URL 칸에 아래 주소를 붙여 넣고 **계속**을 누릅니다.

   ```
   https://yulibrary-tutor-production.up.railway.app/mcp
   ```

4. 이름과 로그인 방법은 채워진 그대로 두고 **추가**를 누릅니다.
5. **연결됨**으로 바뀌었는지 봅니다. 조금 기다려도 「연결되지 않음」으로 나오면 옆의 **연결**을 누릅니다.
6. 새 대화에서 「유리스마 튜터로 중2 과학 공부하자」라고 보냅니다. 도구를 써도 되는지 물으면 **항상 허용**을 누릅니다.

무료 계정은 이렇게 넣는 연결을 하나만 둘 수 있습니다.

### ChatGPT (컴퓨터 앱)

1. 왼쪽 메뉴에서 **플러그인**을 누릅니다.
2. 오른쪽 위의 **추가**를 누르고 **마켓플레이스 추가**를 누릅니다.
3. 출처 칸에 아래 주소를 붙여 넣고 **마켓플레이스 추가**를 누릅니다. 아래 두 칸은 비워 둡니다.

   ```
   https://github.com/daniel8824-del/yurisma-tutor
   ```

4. 목록에서 **유리스마 튜터** 옆의 **+** 를 누릅니다. 안 보이면 목록을 맨 아래까지 내립니다.
5. **+** 가 사라지면 이름을 눌러 열고, 첫 문장을 골라 보냅니다.

다음부터는 새 대화에서 「유리스마 튜터로 중2 과학 공부하자」처럼 부르면 됩니다.

### Claude Code · Codex 처럼 설치를 맡길 수 있는 AI

이렇게 말하면 됩니다.

```
이 MCP를 설치해 줘: https://github.com/daniel8824-del/yurisma-tutor
```

### 어사이드

1. 설정(맥은 ⌘와 쉼표)을 열고 왼쪽의 **도구**, 위쪽의 **MCP**를 누릅니다.
2. 목록 맨 아래의 **추가**를 누릅니다.
3. 이름에 `yurisma-tutor`, 유형은 **원격 HTTPS**, 서버 URL에 아래 주소를 넣습니다. 이름 칸은 영문만 받습니다.

   ```
   https://yulibrary-tutor-production.up.railway.app/mcp
   ```

4. 로그인을 꼭 **없음**으로 바꾸고 **추가**를 누릅니다.

### 주소를 직접 넣는 앱

설정의 MCP 칸에 이름 `yurisma-tutor`와 아래 주소를 넣고, 로그인은 없음으로 둡니다.

```
https://yulibrary-tutor-production.up.railway.app/mcp
```

설치한 뒤 새 대화에서 「유리스마 튜터로 중2 과학 공부하자」라고 말합니다. 도구를 써도 되는지 물으면 허용합니다.

## 쓰는 법

이름을 불러 말하면 됩니다.

- 유리스마 튜터로 중2 과학 공부하자
- 유리스마 튜터, 이 문제 채점해 줘
- 유리스마 튜터로 영어 단어 공부하자, 중3이야
- 유리스마 튜터로 탐구 주제 찾자
- 유리스마 튜터로 독서 감상문 쓰자

## 무엇이 오가나

원격 MCP 서버 하나로 되어 있고, 학생의 컴퓨터에서 도는 프로그램은 없습니다. 로그인도 없습니다.

- 서버로 가는 것: 찾는 낱말, 과목과 단원 이름, 판정이나 검사를 받을 답과 글. 서버는 답을 판정하고 탐구 낱말을 고르려고 그 글을 바깥 판정 모델에 보내고, 원문과 논문은 공개된 도서 · 논문 사이트에서 찾습니다. 궁금한 것에 긴 답을 짓거나 그림을 그릴 때는 그 물음을 바깥 답 모델에도 보냅니다.
- 사진을 올리면 서버가 받아 판정 모델에 넘기고(사진을 붙여 물으면 답 모델에 넘깁니다), 우리 서버에는 남기지 않습니다. 판정 쪽에는 하루 동안 있다가 지워집니다.
- 서버는 학생의 말과 답을 저장하지 않습니다. 이름, 학교 같은 개인정보는 보내지 않도록 되어 있습니다.
- 학생의 컴퓨터에 파일을 남길 수 있는 앱에서만, 학생에게 물어본 뒤 문서 폴더의 「유리스마 튜터」 폴더에 공부 노트를 남깁니다.

## 출처

- 묻는 방식의 바탕: Socratic Tutor (Jane Street, MIT)
- 숙달과 복습 날을 정하는 식: DeepTutor (Data Intelligence Lab, The University of Hong Kong, Apache-2.0)
- 글쓰기의 바탕: Clarity (Addy Osmani, MIT), clarity-ko (daniel8824-del, MIT)
- 수학 문제: MathALÉA (CoopMaths), CC BY-SA
- 영어 예시 지문: 저작권이 풀린 책을 고쳐 쓴 글. 글마다 지은이와 책을 적었습니다.

라이선스 전문은 `LICENSE` 에 있습니다.

## In English

Yurisma Tutor is a Korean-language Socratic tutor for middle and high school students. It opens when the student calls it by name, asks one question at a time, and does not hand over answers first. It is one remote MCP server with no login and nothing to run locally. Search words, subject names, and the answers a student wants checked are sent to that server, which uses an external judgment model, an external answer model (for longer answers and drawings), and public book and paper sources. The server does not store what the student writes.
