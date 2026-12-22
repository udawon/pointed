# pointed

**A Claude Code skill that rewrites a rough request into a short prompt that is clear about what "done" means and leaves the how open.** It returns the prompt and stops; nothing runs until you say so. The skill is written in Korean, but it answers in the language you write in.

대충 쓴 요청을 AI에게 맡기기 좋은 짧은 프롬프트로 다시 써 주는 Claude Code 스킬입니다. 무엇이 되면 끝인지는 또렷하게, 어떻게 할지는 열어 둡니다.

## 전과 후

아래는 스킬이 실제로 내놓은 결과입니다.

**전**

```text
/pointed 로그인 화면에서 엔터 눌러도 로그인이 안 돼. 고쳐줘
```

**후**

```text
로그인 화면에서 아이디와 비밀번호를 넣고 엔터를 눌러도 로그인이 안 돼. 어느 칸에서 엔터를 눌러도 로그인 버튼을 누른 것과 똑같이 동작하게 고쳐 줘. 엔터를 연달아 눌러도 로그인 요청은 한 번만 가야 해. 버튼으로 로그인하는 동작과 화면 모양은 그대로 두고, 실제 화면에서 엔터로 한 번 로그인해 본 다음 원인이 뭐였는지 한 줄로 알려 줘.
```

영어로 쓰면 영어로 돌려줍니다.

**Before**

```text
/pointed my python script that resizes photos is really slow, make it faster
```

**After**

```text
My Python script that resizes photos is really slow. Measure where the time goes first, then fix the biggest cause and keep going as long as there are clear wins. The resized photos should come out the same as they do now: same dimensions, format, orientation and metadata, with no visible loss of quality. Work on copies of the photos, not my originals.

How you speed it up is your call, but only keep changes that make a real difference on this machine. Show me the before and after times on the same batch of photos, and tell me if any output differs from the old version, even slightly.

The script is at <path to script>, and a typical batch of photos is in <path to photos>.
```

프롬프트 아래에는 두 가지가 짧게 붙습니다. 말하지 않았는데 넣은 기준(**더한 것**)과, 취향처럼 사용자만 정할 수 있는 것(**정해 주실 것**)입니다. 마음에 안 드는 기준은 빼면 됩니다.

## 설치

터미널에 한 줄을 붙여 넣습니다.

```bash
git clone https://github.com/udawon/pointed.git ~/.claude/skills/pointed
```

Claude Code를 새로 열고 `/pointed` 뒤에 하고 싶은 일을 평소 말투로 적으면 됩니다. 나온 프롬프트가 괜찮으면 「진행해」라고 하거나, 복사해서 다른 곳에 붙여 넣으세요.

한 프로젝트에서만 쓰려면 `~/.claude/skills/pointed` 대신 그 프로젝트의 `.claude/skills/pointed`에 받습니다.

- 업데이트: `git -C ~/.claude/skills/pointed pull`
- 삭제: `~/.claude/skills/pointed` 폴더를 지웁니다.

## 어떻게 쓰나

- 방법이 떠오르면, 그 방법으로 얻으려던 결과를 대신 적습니다.
- 「좋게」「고급스럽게」는 눈에 보이는 말로 바꿉니다.
- 맞았는지는 시험, 숫자, 원본과의 대조처럼 사용자도 AI도 아닌 것이 말하게 합니다.
- 파일을 찾아보면 나오는 것은 찾아서 쓰고, 모르는 것은 지어내지 않습니다.
- 소제목과 긴 목록 없이, 보통 한두 문단으로 끝냅니다.

규칙은 [SKILL.md](SKILL.md), 예시는 [references/examples.md](references/examples.md)에 있습니다. 말투를 바꾸고 싶으면 예시부터 고치세요.

## 출처와 라이선스

[pstack](https://github.com/cursor/plugins)의 `sharpen` 스킬(Lauren Tan, MIT)에서 출발했습니다. 전문가의 눈으로 보기, 가공 전의 재료에서 시작하기, 밖에서 판정하기, 실험으로 정할 수 있는 것은 실험에 맡기기를 이어받았고, 방법과 도구를 늘어놓는 부분은 뺐습니다. 프롬프트의 길이와 말투는 Addy Osmani의 [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)을 읽고 정했습니다. 두 곳 모두 이 저장소와 제휴 관계가 없습니다.

[MIT](LICENSE). `sharpen`의 라이선스 고지는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)에 있습니다.
