# pointed

**A Claude Code skill for work that is big or hard to put into words.** It looks at your files, interviews you one question at a time until your intent is clear, says it back to you, and only then writes the prompt: sharp about what "done" looks like, open about how to get there. Nothing runs until you say so. The skill is written in Korean, but it talks in the language you write in.

규모가 크거나 말로 풀어 설명하기 어려운 일을 AI에게 맡길 때 쓰는 Claude Code 스킬입니다. 파일을 먼저 살펴보고, 한 번에 하나씩 물어 의도를 끝까지 맞춘 뒤, Opus 5.6이 제 실력을 내기 좋은 프롬프트로 써 줍니다.

「로그인 버튼 색 바꿔 줘」 같은 일에는 필요 없습니다. 그냥 부탁하세요.

## 이렇게 진행됩니다

1. **거친 한마디를 적습니다.** `/pointed 우리 텃밭 계획표 예쁘게 만들어줘. 자료는 notes.txt랑 beds.csv에 있어`
2. **파일부터 봅니다.** 열어 보면 나오는 것은 묻지 않고, 자료끼리 안 맞는 곳을 찾아 둡니다.
3. **한 번에 하나씩 묻습니다.** 질문마다 추천하는 답이 붙어 있어 「응」 한마디로도 넘어갑니다.
4. **이해한 의도를 다섯 줄 안쪽으로 다시 말하고** 맞는지 묻습니다.
5. **프롬프트를 씁니다.** 무엇을 더했고 무엇을 AI에게 맡겼는지도 알려 줍니다. 「진행해」라고 하면 바로 시작하고, 복사해서 다른 곳에 써도 됩니다.

묻는 횟수는 일에 따라 다릅니다. 시험에서는 1번에서 9번이었습니다. 그만 묻고 써 달라고 하면 남은 것은 추천하는 답으로 채웁니다.

## 실제 예시

아래는 시험에서 나온 인터뷰를 줄인 것입니다. 답한 쪽은 사람을 흉내 낸 AI입니다.

> **나** `/pointed` 우리 텃밭 계획표 예쁘게 만들어줘. 주차 넣으면 그림이 바뀌었으면 좋겠어. 자료는 notes.txt랑 beds.csv에 있어
>
> **pointed** 주차를 바꾸는 순간, 눈앞에 어떤 장면이 펼쳐지면 좋겠나요? 저는 「살아 있는 텃밭 모형」을 추천합니다. 밭만 바뀌지 않고 텃밭 전체의 계절이 함께 움직여야, 아이들은 자꾸 주차를 넘겨 보고 싶어지고…
>
> **나** 계절이 통째로 바뀌는 건 좋은데, 흐릿하지 않고 또렷하고 빛 가득한 그림책 펼친 면 같았으면 해요.
>
> **pointed** 다 된 것을 받아 보고, 무엇 두세 가지로 「됐다」 또는 「다시」를 정하시겠어요? 이런 계획표는 흔히 이렇게 망가집니다. 그림은 예쁜데 주차와 작물 상태가 틀리거나, 주차를 바꿔도 색만 조금 달라지거나…

여섯 번 묻고 나온 프롬프트의 앞부분입니다.

```text
우리 텃밭 계획표를 만들어 줘. 주차를 넣으면 그 주의 텃밭이 그림으로 펼쳐지는 화면이야. 자료는 notes.txt와 beds.csv에 있고, 누가 어디서 보는지도 거기 있어. 처음 열면 18주가 보이고, 화면의 말은 영어로 해 줘.

햇빛이 가득한 그림책을 활짝 펼친 것 같았으면 해. 흐릿한 데 없이 또렷하고, 북쪽이 위, 밭의 크기와 자리는 실제 그대로, 비스듬한 느낌은 깊이감만 줄 정도로. 주차를 바꾸면 밭만이 아니라 빛과 그림자, 둘레의 풍경까지 계절이 통째로 바뀌어야 해. 작물은 이름을 가려도 뭔지 알 만큼 제 모습대로 자라고, 이번 주에 딸 것은 글을 읽기 전에 그림이 먼저 알려 줘. (…) 네모 상자에 초록 아이콘만 줄지어 있거나 색만 조금 바뀌면 실패야.

나는 세 가지로 볼 거야. 어느 주차든 자리와 자라는 단계, 딸 것이 자료와 맞는지, 이름을 가려도 작물과 딸 때를 알아보겠는지, 8주와 18주와 27주를 나란히 놓으면 확연히 다른 계절인지. 부딪히면 맞는 게 먼저야.
```

같은 모델에 거친 한 줄을 그대로 보냈을 때(위)와 이 프롬프트를 보냈을 때(아래)의 8주, 18주, 30주입니다.

![거친 한 줄로 만든 텃밭 계획표. 8주, 18주, 30주](images/garden-before.jpg)

![pointed를 거쳐 만든 텃밭 계획표. 8주, 18주, 30주](images/garden-after.jpg)

늘 이만큼 차이 나는 것은 아닙니다. 눈으로 보는 작품에서 가장 크고, 「왜 느린지 찾아 줘」처럼 원래 또렷한 부탁에서는 작습니다. 텃밭이라는 과제는 아래 출처에 적은 글의 예시를 거친 한 줄로 줄인 것입니다.

## 설치

터미널에 한 줄을 붙여 넣습니다.

```bash
git clone https://github.com/udawon/pointed.git ~/.claude/skills/pointed
```

Claude Code를 새로 열고 `/pointed` 뒤에 하고 싶은 일을 평소 말투로 적으면 됩니다. 나온 프롬프트가 괜찮으면 「진행해」라고 하거나, 복사해서 다른 곳에 붙여 넣으세요.

한 프로젝트에서만 쓰려면 `~/.claude/skills/pointed` 대신 그 프로젝트의 `.claude/skills/pointed`에 받습니다.

- 업데이트: `git -C ~/.claude/skills/pointed pull`
- 삭제: `~/.claude/skills/pointed` 폴더를 지웁니다.

## 프롬프트는 이렇게 씁니다

- 인터뷰는 길어도 프롬프트는 짧습니다. 들은 것을 다 옮기면 AI는 적힌 것만 채웁니다.
- 넣는 것은 넷입니다. 만들 것과 재료, 힘주어 말한 것, 무엇으로 채점할지, AI가 알 수 없는 사실.
- 「예쁘게」「좋게」는 눈에 보이는 장면으로 바꿉니다.
- 배치, 순서, 방법은 AI가 정하게 둡니다.
- 모르는 숫자와 사실은 지어내지 않습니다.

규칙은 [SKILL.md](SKILL.md), 예시는 [references/examples.md](references/examples.md)에 있습니다. 말투를 바꾸고 싶으면 예시부터 고치세요.

## 출처와 라이선스

[pstack](https://github.com/cursor/plugins)의 `sharpen` 스킬(Lauren Tan, MIT)에서 출발했습니다. 전문가의 눈으로 보기, 가공 전의 재료에서 시작하기, 밖에서 판정하기, 실험으로 정할 수 있는 것은 실험에 맡기기를 이어받았고, 방법과 도구를 늘어놓는 부분은 뺐습니다. 한 번에 하나씩, 추천하는 답과 함께 묻는 방식은 Matt Pocock의 [`grill-me`](https://github.com/mattpocock/skills)(MIT)에서 배웠습니다. 프롬프트의 길이와 말투는 Addy Osmani의 [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)을 읽고 정했습니다. 모두 이 저장소와 제휴 관계가 없습니다.

[MIT](LICENSE). `sharpen`의 라이선스 고지는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)에 있습니다.
