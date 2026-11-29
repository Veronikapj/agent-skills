# agent-skills

개인적으로 만들어 쓰는 AI 에이전트 스킬 모음입니다.

## 포함된 스킬

| 스킬 | 설명 | 경로 |
|---|---|---|
| `my-style-writing` | AI 특유의 과장된 표현(AI slop)을 걷어내고, 담백한 실무/Android 개발자 문체로 기술 글·발표 기획서·CFP·스레드 글을 교정·작성합니다. | [skills/my-style-writing/SKILL.md](./skills/my-style-writing/SKILL.md) |
| `my-slide-design` | 행사별 템플릿·색상 가이드에 맞춰 적응하는 발표 슬라이드 시각 설계 기준과 시각/테크니컬 라이터 듀얼 검수 워크플로우를 정의합니다. | [skills/my-slide-design/SKILL.md](./skills/my-slide-design/SKILL.md) |

## 설치 방법

원하는 에이전트의 전역 스킬 디렉터리에 복사하거나 심볼릭 링크를 걸어 사용합니다.

```bash
git clone https://github.com/Veronikapj/agent-skills.git ~/agent-skills

# Antigravity
ln -s ~/agent-skills/skills/my-style-writing ~/.gemini/config/skills/my-style-writing
ln -s ~/agent-skills/skills/my-slide-design ~/.gemini/config/skills/my-slide-design

# Claude Code
ln -s ~/agent-skills/skills/my-style-writing ~/.claude/skills/my-style-writing
ln -s ~/agent-skills/skills/my-slide-design ~/.claude/skills/my-slide-design
```
