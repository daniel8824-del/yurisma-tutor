# 유리스마 튜터

답을 먼저 알려 주지 않고 한 번에 하나씩 물어서 스스로 말하게 하는 공부 튜터입니다. 중학생과 고등학생의 교과 단원, 개념, 수학 문제, 영어 지문과 어휘, 탐구 주제, 보고서와 글쓰기, 고전 읽기를 함께합니다.

## Claude 에 설치하기

1. Claude 에서 [플러그인 화면](https://claude.ai/customize/plugins)을 엽니다.
2. **Add** 를 누르고 **Add marketplace** 를 고릅니다.
3. 이 주소를 붙여 넣습니다: `https://github.com/daniel8824-del/yurisma-tutor`
4. 목록에 나온 「유리스마 튜터」(yurisma-tutor)를 추가합니다.
5. 새 대화에서 「유리스마 튜터로 중2 과학 공부하자」처럼 이름을 불러 시작합니다.

로그인이나 열쇠는 필요 없습니다. Claude Code 에서는 이렇게 설치합니다.

```
/plugin marketplace add daniel8824-del/yurisma-tutor
/plugin install yurisma-tutor@yurisma
```

## 쓰는 법

설치하고 유라이브러리 커넥터를 연결한 뒤, 이름을 불러 말하면 됩니다. 이름을 부르지 않으면 열리지 않습니다.

- 유리스마 튜터로 중2 과학 공부하자
- 유리스마 튜터, 이 문제 채점해 줘
- 유리스마 튜터로 영어 단어 공부하자, 중3이야
- 유리스마 튜터로 탐구 주제 찾자
- 유리스마 튜터로 독서 감상문 쓰자

## 무엇이 오가나

이 플러그인은 스킬 하나와 원격 MCP 서버 하나(유라이브러리)로 되어 있고, 학생의 컴퓨터에서 도는 프로그램은 없습니다. 로그인도 없습니다.

- 서버로 가는 것: 찾는 낱말, 과목과 단원 이름, 판정이나 검사를 받을 답과 글. 서버는 답을 판정하고 탐구 낱말을 고르려고 그 글을 바깥 판정 모델에 보내고, 원문과 논문은 공개된 도서 · 논문 사이트에서 찾습니다.
- 서버는 학생의 말과 답을 저장하지 않습니다. 이름, 학교 같은 개인정보는 보내지 않도록 되어 있습니다.
- 학생의 컴퓨터에 파일을 남길 수 있는 앱에서만, 학생에게 물어본 뒤 문서 폴더의 「유리스마 튜터」 폴더에 공부 노트를 남깁니다.

## 출처

- 묻는 방식의 바탕: Socratic Tutor (Jane Street, MIT)
- 글쓰기의 바탕: Clarity (Addy Osmani, MIT), clarity-ko (daniel8824-del, MIT)
- 수학 문제: MathALÉA (CoopMaths), CC BY-SA
- 영어 예시 지문: 저작권이 풀린 책을 고쳐 쓴 글. 글마다 지은이와 책을 적었습니다.

라이선스 전문은 `LICENSE` 에 있습니다.

## In English

Yurisma Tutor is a Korean-language Socratic tutor for middle and high school students. It opens when the student calls it by name, asks one question at a time, and does not hand over answers first. It bundles one skill and one remote MCP server. Search words, subject names, and the answers a student wants checked are sent to that server, which uses an external judgment model and public book and paper sources. The server does not store what the student writes.
