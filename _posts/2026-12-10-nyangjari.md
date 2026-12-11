---
layout: post
title: "냥자리"
permalink: /portfolio/nyangjari/
slug: nyangjari
date: 2026-12-10
project: true
group: puzzle
order: 1
icons:
  - {file: nyangjari.png, alt: "냥자리 앱 아이콘"}
tags: [Unity, CSharp, VContainer, R3, UniTask, DOTween, Localization]
excerpt: "고양이 로직 퍼즐 1인 개발. 사람의 풀이 기법을 흉내 내는 솔버로 난이도와 '생각 힌트'를 만들고, 해가 하나뿐인 레벨 1,625개를 시드 기반 생성기로 뽑았습니다."
stats:
  - {k: 상태, v: "APK 0.1.0 · 미출시"}
  - {k: 개발, v: "1인"}
  - {k: 레벨, v: "1,625개"}
  - {k: 플랫폼, v: "Android"}
toc: true
comments: false
feature: assets/img/portfolio/nyangjari.jpg
---

<div class="pf-panel">
  <table>
    <tr><td><strong>프로젝트 유형</strong></td><td>개인 프로젝트 · 1인 개발 (기획 · 프로그래밍 · UI · 아트 디렉션)</td></tr>
    <tr><td><strong>기간</strong></td><td>2026.12</td></tr>
    <tr><td><strong>사용 소프트웨어</strong></td><td>Unity 6, Git, Claude Code (Unity MCP)</td></tr>
    <tr><td><strong>사용 언어 · 스택</strong></td><td>C#, VContainer, R3, UniTask, DOTween, Unity Localization, Addressables, Mobile Notifications, Unity Test Framework</td></tr>
    <tr><td><strong>담당 역할</strong></td><td>퍼즐 규칙 · 솔버 · 레벨 생성기 · 힌트 · 메타(수집 / 방 꾸미기 / 데일리 / 이벤트) · UI 전체</td></tr>
    <tr><td><strong>성과</strong></td><td>레벨 1,625개 (메인 1,000 · 데일리 365 · 이벤트 60 · 두 마리 200) &nbsp;|&nbsp; 🌏 한국어 · English · 日本語 &nbsp;|&nbsp; 테스트 190여 건</td></tr>
    <tr><td><strong>코드</strong></td><td><a href="https://github.com/mmmdong/portfolio-code/tree/main/nyangjari">GitHub</a> — 솔버 · 레벨 생성기 · 힌트 · 제스처 · 테스트 (13개 파일)</td></tr>
  </table>
</div>

## 1) 프로젝트 개요

### 장르 및 플랫폼

- 로직 퍼즐 (Android, 세로 화면)
- 색으로 나뉜 n×n 판에 고양이를 앉히는 규칙 퍼즐. 판 크기는 5×5 부터 11×11 까지.

### 규칙

- 가로줄 · 세로줄 · 색 구역마다 고양이가 **한 마리씩** (두 마리 모드는 두 마리씩)
- 고양이끼리는 대각선으로도 **붙어 앉을 수 없음**
- 한 번 누르면 X, 빠르게 두 번 누르면 고양이. 끌면 여러 칸에 한꺼번에 X.
- 틀린 자리에 고양이를 놓으면 빨간 X 가 남고 하트를 하나 잃음 (하트 3개)

<div style="display:flex; gap:8px; flex-wrap:wrap; margin:16px 0;">
  <img src="/images/portfolio/nyangjari/TutorialCard.jpg" alt="규칙 카드" style="flex:1; min-width:160px; max-width:240px; border-radius:6px;"/>
  <img src="/images/portfolio/nyangjari/PuzzleMidGame.jpg" alt="퍼즐 진행 중" style="flex:1; min-width:160px; max-width:240px; border-radius:6px;"/>
  <img src="/images/portfolio/nyangjari/PuzzleTwoCat.jpg" alt="두 마리 모드" style="flex:1; min-width:160px; max-width:240px; border-radius:6px;"/>
</div>

### 주요 특징

- **세 가지 힌트** — X 힌트(확실히 빈 칸), 고양이 힌트(정답 한 칸), 생각 힌트(다음 논리 한 수를 "3번째 가로줄", "분홍 구역" 처럼 플레이어의 말로 설명)
- **메타 콘텐츠** — 고양이 30종 수집(일반 20 · 희귀 7 · 한정 3), 방 꾸미기, 데일리 퍼즐 달력, 주간 이벤트, 연승 · 칭호
- **접근성** — 색약 모드, 9×9 이상 판의 핀치 줌(한 칸이 44pt 가 되도록), 고양이 주변 자동 X 옵션

<div style="display:flex; gap:8px; flex-wrap:wrap; margin:16px 0;">
  <img src="/images/portfolio/nyangjari/LobbyScreen.jpg" alt="로비" style="flex:1; min-width:140px; max-width:180px; border-radius:6px;"/>
  <img src="/images/portfolio/nyangjari/RoomScreen.jpg" alt="방 꾸미기" style="flex:1; min-width:140px; max-width:180px; border-radius:6px;"/>
  <img src="/images/portfolio/nyangjari/CollectionScreen.jpg" alt="고양이 컬렉션" style="flex:1; min-width:140px; max-width:180px; border-radius:6px;"/>
  <img src="/images/portfolio/nyangjari/DailyScreen.jpg" alt="데일리 퍼즐" style="flex:1; min-width:140px; max-width:180px; border-radius:6px;"/>
  <img src="/images/portfolio/nyangjari/EventScreen.jpg" alt="주간 이벤트" style="flex:1; min-width:140px; max-width:180px; border-radius:6px;"/>
</div>

---

## 2) 개발 과정

**Engine & Language** `Unity 6` `C#`

**Architecture** `VContainer` DI + 화면마다 View 계약(interface)과 Presenter 를 나눈 MVP. 퍼즐 규칙 · 솔버 · 생성기 · 힌트 · 메타는
`Nyangjari.Core` 어셈블리에 두고 `noEngineReferences` 로 UnityEngine 참조를 끊었습니다 — 엔진 없이 테스트하고 에디터 밖에서 병렬로 돌리기 위해서입니다.

**Core Libraries** `R3` `UniTask` `DOTween` — 상태 구독, 비동기 화면 전환, UI 연출

**Content** 레벨은 런타임에 만들지 않고 에디터 메뉴에서 미리 생성해 JSON 팩으로 넣습니다. 아트는 AI 이미지 생성으로 만들고 import 설정과 배치를 직접 맞췄습니다.

---

## 3) 핵심 기술 구현

### 3-1. 사람의 풀이 기법을 흉내 내는 솔버

<img src="/images/portfolio/nyangjari/PuzzleThink.jpg" alt="생각 힌트" style="width:100%; max-width:300px; border-radius:6px; margin:16px 0;"/>

**개요**

판을 "푸는" 솔버가 아니라, 사람이 쓰는 추론 기법 6가지를 쉬운 것부터 순서대로 시도하는 솔버(`TechniqueSolver`)를 만들었습니다.
이 솔버 하나가 레벨 검증, 난이도 점수, 생각 힌트를 모두 맡습니다.

**문제 상황**

백트래킹 솔버는 답은 내지만 **"왜 그 칸인지"** 를 말해주지 못합니다.
난이도를 판 크기로만 매기면 같은 7×7 안에서도 체감 난이도가 들쭉날쭉하고, 찍어야만 풀리는 판이 섞여 들어옵니다.

**해결 전략**

- 기법을 T1~T6 로 나누고 매번 가장 쉬운 기법부터 적용
  (T1 막기 → T2 남은 한 칸 → T3 구역 가두기 → T4 강제 → T5 비둘기집(구역 2~4개 묶음) → T6 짧은 모순)
- 각 단계는 지운 칸 · 놓은 칸 · 근거가 된 줄과 구역을 `Step` 으로 남김 → 생각 힌트가 이걸 그대로 문장으로 바꿔 강조 표시
- 기법별 가중치(1, 1, 3, 5, 8, 13)를 합산해 난이도 점수로 사용. 찍기 없이 끝까지 풀리지 않는 판은 레벨로 채택하지 않음
- T6(가정 후 모순)는 메인 151레벨 이후와 두 마리 모드에서만 허용

**결과**

모든 레벨이 논리만으로 풀린다는 보장과, 힌트가 다음 한 수를 근거와 함께 보여주는 기능을 같은 코드로 얻었습니다.

<details markdown="1">

<summary>코드 — 쉬운 기법부터 시도하는 한 단계 (<code>Assets/Scripts/Core/Solver.cs</code>)</summary>

```csharp
public static class TechniqueSolver
{
    public const int MaxTechnique = 6;
    public static readonly int[] Weights = { 0, 1, 1, 3, 5, 8, 13 };

    /// <summary>First technique (T1 upward) that makes progress, or null when stuck or the state is broken.</summary>
    public static Step NextStep(SolverState s, bool allowT6)
    {
        var st = new Step();
        for (var t = 1; t <= (allowT6 ? 6 : 5) && !s.Broken; t++)
        {
            st.Clear();
            if (!Try(s, t, st)) continue;
            st.Technique = t;
            return st;
        }
        return null;
    }

    public static SolveResult SolveLogically(Grid grid, bool allowT6)
    {
        var r = new SolveResult { State = new SolverState(grid) };
        for (Step st; (st = NextStep(r.State, allowT6)) != null;)
        {
            r.State.Apply(st);
            r.Steps.Add(st);
            r.Counts[st.Technique]++;
            r.Score += Weights[st.Technique];   // 난이도 = 쓰인 기법의 가중 합
        }
        r.Solved = r.State.Solved;
        return r;
    }
}
```

</details>

---

### 3-2. 해가 하나뿐인 레벨을 뽑는 시드 기반 생성기

<img src="/images/portfolio/nyangjari/Puzzle11.jpg" alt="11x11 판" style="width:100%; max-width:300px; border-radius:6px; margin:16px 0;"/>

**개요**

레벨 1,625개를 손으로 만들 수 없어 생성기를 만들었습니다. 같은 시드면 언제나 같은 판이 나오도록 설계해, 팩을 다시 뽑아도 결과가 바뀌지 않습니다.

**문제 상황**

구역을 무작위로 나누면 답이 여러 개인 판이 대부분입니다. 답이 둘 이상이면 플레이어가 논리로 풀다 막히고, 결국 찍어야 합니다.

**해결 전략**

1. 서로 닿지 않는 고양이 배치(정답)를 먼저 정함
2. 각 고양이 칸에서 구역을 flood fill 로 키움 → 구역마다 정답 고양이가 정확히 한 마리
3. **경계 수선(hill-climb)** — 다른 답이 많이 쓰는 경계 칸을 옆 구역으로 옮겨보고, 남는 해의 수가 가장 적어지는 이동을 채택. 해가 1개가 될 때까지 반복
4. 해 세기는 비트마스크 + MRV(남은 칸이 가장 적은 줄부터) 백트래킹으로 빠르게
5. 3-1 의 솔버가 찍기 없이 풀어야 최종 채택
6. 크기 구간마다 점수를 정렬해 톱니 모양으로 배치 — 10, 20, 30… 레벨은 '어려움', 15, 25, 35… 레벨은 쉬어 가는 '쉬움'

생성은 에디터 메뉴에서 `Parallel.For` 로 돌리고, 결과는 레벨 단위로 JSONL 캐시에 쌓아 중단하거나 개수를 늘려도 이어서 뽑습니다. 레벨마다 기법 사용 내역과 점수를 CSV 리포트로 남겨 난이도 곡선을 확인했습니다.

**결과**

메인 1,000 · 데일리 365 · 이벤트 60 · 두 마리 200 레벨 전부가 해 1개 + 논리 풀이 가능을 만족하고, 레벨 번호에 따라 난이도가 고르게 오릅니다.

<details markdown="1">

<summary>코드 — 한 번의 생성 시도 (<code>Assets/Scripts/Core/Generator.cs</code>)</summary>

```csharp
/// <summary>One attempt. False when the solution search, k=2 pairing, repair or logic check fails; retry with the next seed.</summary>
public static bool TryGenerate(int size, int k, ulong seed, GenOptions opt, out Level level)
{
    level = null;
    var rng = new Rng(seed);
    var cats = Solution(size, k, rng);                                    // 1. 정답 배치
    var region = cats == null ? null : k == 1 ? Grow(size, cats, rng)     // 2. 구역 키우기
                                              : Pair(size, cats, rng);   //    (두 마리: 반쪽 구역 짝짓기)
    if (region == null || !Repair(size, k, region, cats, opt.repairIters, rng)) return false; // 3. 해 1개까지 수선
    var r = TechniqueSolver.SolveLogically(new Grid(size, k, region), opt.allowT6);
    if (!r.Solved) return false;                                          // 5. 논리로 안 풀리면 버림
    level = new Level { size = size, k = k, regions = Letters(region), solution = cats, score = r.Score, tech = r.Tech };
    return true;
}
```

</details>

---

### 3-3. 틀린 X 에 속지 않는 힌트

<img src="/images/portfolio/nyangjari/PuzzleMistake.jpg" alt="실수 표시" style="width:100%; max-width:300px; border-radius:6px; margin:16px 0;"/>

**개요**

힌트는 플레이어가 지금까지 둔 표시에서 출발해 다음 한 수를 계산합니다.

**문제 상황**

플레이어의 X 는 틀릴 수 있습니다. 정답 칸에 잘못 친 X 를 사실로 받아들이면 솔버가 그 위에서 추론을 이어가 **틀린 힌트** 를 내놓습니다.

**해결 전략**

- 힌트용 상태에는 플레이어의 고양이와 **맞는 X 만** 넣고, 정답 칸에 친 X 는 무시
- X 힌트 결과에서 정답 칸을 한 번 더 걸러내는 안전벨트를 두고, 걸러진 게 있으면 솔버 버그로 로그를 남김
- "X 힌트에는 정답 칸이 절대 없다" 를 여러 판 · 여러 진행 상태에서 속성 테스트로 검증

**결과**

플레이어가 실수를 쌓은 상태에서도 힌트가 정답을 지우는 일이 없습니다.

<details markdown="1">

<summary>코드 — 힌트 상태와 안전벨트 (<code>Assets/Scripts/Core/Hints.cs</code>)</summary>

```csharp
public static SolverState State(Board board)
{
    var m = board.Marks;
    var cells = Enumerable.Range(0, m.Count);
    return new SolverState(board.Grid,
        cells.Where(c => m[c] == Mark.Cat),
        // 빨간 X(확정 오답)와, 정답이 아닌 칸의 X 만 '빈 칸' 으로 믿는다
        cells.Where(c => m[c] == Mark.WrongX || m[c] == Mark.X && System.Array.IndexOf(board.Level.solution, c) < 0));
}

public static List<int> XHint(Board board, bool allowT6, out bool dropped)
{
    var raw = XHintRaw(board, allowT6);
    var safe = raw.Except(board.Level.solution).ToList();
    dropped = safe.Count != raw.Count;   // true 면 솔버 버그: App 이 에러 로그
    return safe;
}
```

</details>

---

### 3-4. 엔진과 분리한 제스처 판정

**개요**

탭 · 더블탭 · 드래그 · 핀치를 판정하는 `BoardGesture` 를 UnityEngine 없이 순수 C# 로 만들었습니다. 시간은 이벤트마다 인자로 받습니다.

**문제 상황**

"한 번 = X, 두 번 = 고양이" 규칙에서는 더블탭의 첫 탭이 이미 X 를 찍어버립니다.
탭을 300ms 늦게 처리하면 반응이 굼뜨고, 그냥 두면 고양이 밑에 X 가 남거나 되돌리기 기록이 꼬입니다.

**해결 전략**

- 탭은 손을 떼는 즉시 처리하고, 두 번째 탭이 같은 칸에서 0.3초 안에 오면 보드가 **직전 탭의 X 를 기록 없이 되돌린 뒤** 고양이를 놓음
- 칸 경계를 넘거나 20px 이상 움직이면 드래그(탭으로 처리하지 않음), 두 번째 손가락이 닿으면 드래그를 취소하고 핀치로 전환
- 되돌리기는 X 묶음만 대상 — 고양이와 실수는 되돌릴 수 없어 하트 규칙을 우회할 수 없음
- 시간을 주입받으므로 EditMode 테스트에서 프레임 없이 터치 시나리오를 재현

**결과**

입력 지연 없이 한 손 조작이 가능하고, 제스처 규칙은 테스트 12건으로 고정했습니다.

---

### 3-5. 테스트로 지킨 1인 개발

**개요**

혼자 개발하면 리뷰어가 없습니다. 그 자리를 자동 테스트로 채웠습니다.

**해결 전략**

- **EditMode** — 규칙, 제스처, 솔버 기법별, 생성기 결정성, 힌트 속성, 세이브 손상 시 백업 복구 · 구버전 세이브 호환, 레벨 팩 무결성(해 1개 · 논리 풀이 가능)
- **PlayMode** — 로비 → 퍼즐 → 결과 → 상자 → 컬렉션 등 실제 화면 흐름 55건
- **화면 캡처 테스트** — 13개 화면을 3개 언어 × 2개 해상도(1080×1920, 펀치홀을 흉내 낸 1080×2400)로 자동 캡처하고,
  같은 화면 순회로 모든 언어 · 해상도의 **텍스트 넘침** 을 검사해 번역 길이 문제를 빌드 전에 잡음

**결과**

EditMode · PlayMode 합쳐 190여 건의 테스트가 기능 추가마다 회귀를 막고, 이 페이지의 스크린샷도 그 캡처 테스트가 만든 것입니다.
