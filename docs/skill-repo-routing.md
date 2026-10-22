# 스킬 레포 운영 룰

## Rules

1. boundary: kuma-studio 자체 운영 skill 은 `kuma-studio/skills/`, 그 외는 자기 레포.
   - Why: kuma-studio 는 GitHub public 이라 외부 fork 코드 들어가면 어색하고 노이즈.
     반면 ElevenLabs / cmux 같은 cross-project 자산은 kuma-studio 의 자식이 아니다.
   - How to apply: skill 이 kuma-studio 한 프로젝트에만 쓰이면 `kuma-studio/skills/`,
     여러 프로젝트 가로지르거나 외부 도구 운영이면 자기 레포.

2. 새 보강 위치 라우팅.
   - Why: 어디 박을지 헷갈릴 때 1번 결정 트리로 빠르게 라우팅.
   - How to apply (결정 트리):
     - (a) marketplace skill 의 본문 강제 필요 →
           해당 fork 레포(`<fork>/SKILL.md`) 에 patch.
     - (b) alex 만의 신규 절차 →
           새 own 레포(`~/Documents/workspace/personal/<name>`, 비공개 원격) +
           `kuma skill install <폴더>` 로 등록.
     - (c) 도메인 어휘 / 카탈로그 (voice_id 리스트, model 비교 등) →
           `~/.kuma/vault/domains/<topic>.md`.
     - (d) 1회성 사건 카드 (trigger / symptom / cause / procedure) →
           `~/.kuma/vault/learnings/` (kuma-lesson promote --to vault 로).
     - (e) 운영 룰 본문 (이 페이지처럼) →
           결정이면 kuma-studio `DECISIONS.md`, 절차면 그 스킬 (`SKILL.md` 또는 그 스킬 `docs/`).

3. fork 떠진 marketplace skill 의 upstream 업뎃 따라잡기.
   - Why: upstream 이 새 기능 / 버그 픽스 push 하면 우리도 받아야 함.
   - How to apply:
     ```
     cd ~/Documents/workspace/personal/<fork>
     git fetch upstream
     git merge upstream/main      # 또는 git rebase upstream/main
     # 충돌 시 우리 patch 의도 우선
     git push origin main
     ```

4. fork patch 작성 패턴 — 머지(merge, 합치기) 충돌 줄이기.
   - Why: upstream 파일을 많이 건드릴수록 다음 머지 충돌 폭증.
   - How to apply:
     - patch 는 작은 commit 으로 분리한다 (squash 안 함). cherry-pick / 재적용 쉽게.
     - upstream 파일을 큰 폭으로 리팩터(refactor, 구조 개편) 하지 않는다.
     - 우리 only 추가 파일은 prefix (`SKILL.kuma.md`, `notes.kuma.md` 같이) 로 두면 충돌 0%.

5. 출처 메타 SSoT = 각 레포의 git (어디 설치됐는지는 쿠마 등록부가 기록한다).
   - Why: 어떤 레포가 fork 인지 own 인지, upstream / origin 이 어디인지, 우리 patch 가
     무엇인지를 그 레포가 스스로 말한다. 알렉스 안 기억해도 명령 한 번이면 답.
   - How to apply:
     - `origin`: 우리 GitHub repo (예: `github.com/aldegad/elevenlabs-skills`).
     - `upstream`: 원본 marketplace repo (own only 면 없음).
     - 우리 patch: `git log upstream/main..main` 의 커밋들. lesson promote 시 커밋 하나.

6. 스킬 설치는 `kuma skill install`.
   - Why: 스킬을 엔진 폴더에 거는 기록과 실행은 쿠마 등록부 하나가 맡는다. 두 설치기가 같은 자리를 다투지 않게 한다.
   - How to apply: 스킬 폴더 위치나 이름이 바뀌면 `kuma skill uninstall <id>` 후
     `kuma skill install <새 폴더>`.

## Roster

어떤 스킬이 어느 폴더·레포에서 설치되는지는 쿠마 등록부가 유일한 기록이다(`kuma skill list`).
출처(remote·patch)는 각 레포의 git 이 적는다. 여기에 사본 표를 두지 않는다.

엔진별로 다른 skill flavor 를 ship 하는 repo (예: `deep-research-skills` 는 Claude→`research-en`,
Codex→`research-codex-en`) 는 flavor 폴더마다 `kuma skill install <flavor 폴더> --id <id> --engines <엔진>`
로 따로 설치한다.
