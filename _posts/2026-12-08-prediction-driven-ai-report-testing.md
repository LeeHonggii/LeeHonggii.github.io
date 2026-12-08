---
title: "잘 나온 AI 결과를 고르는 대신, 예상 결과부터 쓰는 테스트"
date: 2026-12-08 17:00:00 +0900
categories: [AI]
tags: [AI테스트, 예상결과먼저, Playwright, 입력판독, 리포트생성]
---

시연 하루 전에 시나리오를 돌려 보면 늘 비슷한 일이 벌어진다. 몇 번 돌려서 리포트가 잘 나온 활동 하나를 고르고, 그 활동으로 시연하자고 마음먹는다. 그 순간부터 그 시나리오는 테스트가 아니라 연출이 된다.

이번에 이 방식을 그만두기로 했다. 먼저 코드와 규칙, 프롬프트를 읽고 이 조작을 하면 이런 출력이 나와야 한다는 예상을 적는다. 그다음에 실제로 조작해 보고, 어긋나는 곳을 조사한다.

아래는 그 과정에서 쓴 스크립트 세 개다. 이 기록은 원본 개발 로그가 아니라 과거 작업을 다시 정리한 것이어서, 이 방식이 끝까지 적용됐는지는 단정하지 못한다. 결과 수치는 쓰지 않았다. 재 둔 값이 이 글에 없기 때문이다.

## 무엇을 맞춰 보는가

대상은 학생이 캔버스 위에서 도형과 교구를 움직인 기록(recording)을 받아 풀이 리포트를 만드는 파이프라인이다. 기록은 좌표와 요소 id의 목록이다. 이것을 "무엇을 어떻게 옮겼는가"라는 글로 바꾸는 입력 판독 계층이 있고, 그 글을 AI가 읽어 판단한다.

리포트가 이상하게 나오면 원인은 둘 중 하나다. 판독 계층이 조작을 못 읽었거나, 읽었는데 AI가 잘못 판단했거나. 둘이 섞이면 프롬프트를 고쳐도 소용이 없다. 입력이 빠진 걸 프롬프트로 메우려는 셈이 되기 때문이다. 그래서 테스트 단계를 둘로 쪼갰다. 판독 계층은 AI 없이 확인하고, 그다음에 규칙과 AI를 본다.

## 조작을 스크립트로 만든다

첫 번째는 조작 재생기다. 실제 뷰어 컴포넌트를 헤드리스 브라우저에 띄우고, `[동작, 좌표...]` 배열로 쓴 시나리오를 그대로 실행한 뒤 마지막에 기록을 뽑는다.

```mjs
// 시나리오 = [['drag', x1, y1, x2, y2], ['click', x, y], ['type', '12'], ...]
const [id, stepsJson, tag] = process.argv.slice(2);
const steps = JSON.parse(stepsJson || '[]');
// ... 프로젝트 JSON 로드, 뷰어 요소 생성, loadData 후 렌더 대기 ...
await p.screenshot({ path: `${dir}/0.png` });
let n = 0;
for (const s of steps) {
  const [op, ...a] = s;
  if (op === 'drag') {
    const [x1, y1, x2, y2] = a;
    await p.mouse.move(x1, y1); await p.mouse.down();
    await p.mouse.move((x1 + x2) / 2, (y1 + y2) / 2, { steps: 6 });
    await p.mouse.move(x2, y2, { steps: 6 });
    await p.mouse.up();
  }
  else if (op === 'click') await p.mouse.click(a[0], a[1]);
  else if (op === 'sclick') { await p.keyboard.down('Shift'); await p.mouse.click(a[0], a[1]); await p.keyboard.up('Shift'); }
  else if (op === 'cclick') { await p.keyboard.down('Control'); await p.mouse.click(a[0], a[1]); await p.keyboard.up('Control'); }
  else if (op === 'dbl') await p.mouse.dblclick(a[0], a[1]);
  else if (op === 'type') await p.keyboard.type(String(a[0]), { delay: 60 });
  else if (op === 'key') await p.keyboard.press(a[0]);
  else if (op === 'wait') await p.waitForTimeout(a[0]);
  await p.waitForTimeout(700);
  await p.screenshot({ path: `${dir}/${++n}.png` });
}
const rec = await p.evaluate(async () => await window.__el.getRecording());
fs.writeFileSync(`${dir}/rec.json`, JSON.stringify(rec));
console.log(dir, '요소', (rec.elements || []).length, '이력', (rec.historyStack || []).length);
```

**drag를 세 구간으로 나눈 이유.** `mouse.move`를 한 번만 하면 이동 이벤트가 한 번만 발생한다. 실제 사람 손은 그렇게 움직이지 않는다. 뷰어가 중간 이동 이벤트에 반응하는 코드라면 시작점과 끝점만 있는 드래그는 다른 경로를 탄다. 중간 지점을 하나 끼우고 각 구간을 6스텝으로 쪼갰다.

**매 스텝 스크린샷.** 조작마다 700ms를 기다리고 화면을 저장한다. 예상과 다른 결과가 나왔을 때 어느 조작에서 갈렸는지 사진으로 거슬러 올라가기 위해서다.

**끝에서 `getRecording()`을 부르는 이유.** 판독 계층이 입력으로 받는 것과 같은 형식이 필요했다. 화면이 아니라 기록 자체를 뽑아야 다음 단계에서 같은 데이터로 비교할 수 있다.

## 판독 계층이 조작을 읽었는가

두 번째 스크립트는 이 글의 중심이다. 시작 화면과 끝 화면에서 달라진 요소를 하나씩 뽑는다. 그 요소 하나만 끝 상태로 바꾼 가짜 화면을 만들어 판독기에 넣고, 판독 결과가 시작 화면의 판독과 달라지는지 본다. 달라지지 않으면 그 조작은 판독에 나타나지 않은 것이다.

```py
def check(aid, tag):
    """뷰어에서 푼 기록의 끝 화면에서 달라진 요소를 하나씩 시작 화면에 넣어 읽고,
    판독이 그대로면 「안 나타남」으로 적는다."""
    U.HandRead.cached = U.no_call          # AI 호출 차단 — 판독 규칙만 본다
    # ... 활동 JSON·캔버스 JSON 로드, 케이스 생성, 시작 프레임(first) 확보 ...
    end = json.load(open(f"{PLAY}/{aid}_{tag}/rec.json"))["elements"]
    s, e = {x.get("id"): x for x in first["elements"]}, {x.get("id"): x for x in end}
    base = U.reading(rec, first, first["elements"])
    rows = []
    for i in set(s) | set(e):
        if s.get(i) == e.get(i) or U.what(s.get(i), e.get(i)) == "겉 칸만":
            continue
        mixed = [e[i] if x.get("id") == i and i in e else x
                 for x in first["elements"] if x.get("id") != i or i in e] \
                + ([e[i]] if i not in s else [])
        a, b = s.get(i) or {}, e.get(i) or {}
        rows.append({"요소": U.name(b or a), "id": i, "바뀐 것": U.what(s.get(i), e.get(i)),
                     "시작": [a.get("x"), a.get("y")], "끝": [b.get("x"), b.get("y")],
                     "판독에 나타남": U.reading(rec, first, mixed) != base})
    whole = U.reading(rec, first, end)
    # ...
    for r in rows:
        print("  " if r["판독에 나타남"] else "!!", r["요소"], r["바뀐 것"], r["시작"], "→", r["끝"])
```

**`HandRead.cached = no_call`로 AI를 끈다.** 판독이 달라졌는지만 보고 싶은데 AI가 끼면 호출마다 문장이 흔들린다. 같은 입력에 다른 판독이 나오면 "달라졌다"가 조작 때문인지 흔들림 때문인지 알 수 없다. 그래서 판독 규칙 부분만 결정적으로 돌린다.

**요소를 하나씩 갈아 끼우는 이유.** 끝 화면 전체를 한 번에 읽으면 여러 변화가 뒤섞여서 어느 것이 빠졌는지 안 보인다. 한 번에 하나만 바꾸면 "이 조작이 판독에 잡히는가"라는 질문에 요소마다 참/거짓으로 답이 나온다.

**`mixed`를 만드는 리스트 컴프리헨션이 지저분한 이유.** 요소가 새로 생긴 경우, 사라진 경우, 위치만 바뀐 경우를 한 식에서 다뤄서 그렇다. 지금 보면 세 경우를 나눠 쓰는 편이 읽기 쉽겠다. 아직 안 고쳤다.

**"겉 칸만"은 건너뛴다.** 겉모습만 바뀐 요소는 풀이와 무관하다고 보고 비교에서 뺐다. 이 분류 기준(`U.what`)이 맞는지는 별도로 봐야 한다. 기준이 틀렸다면 "안 나타남" 목록에서 정작 중요한 것을 빼먹은 셈이다.

출력에서 `!!`가 붙은 줄이 예상과 어긋난 지점이다. 이 줄은 AI의 잘못이 아니라 입력 쪽의 구멍으로 분류한다.

## 규칙의 한 가지가 실제 기록에서 얼마나 타는가

세 번째는 성격이 다르다. 시나리오를 직접 짜는 대신, 이미 쌓인 실제 풀이 기록에 규칙을 통째로 돌려서 특정 가지가 몇 번 타는지 센다. 어떤 가지가 새로 생겼을 때 "이게 실제로 일어나기는 하나"를 보려고 썼다.

```py
class FirstPick:
    def pick(self, state, name, q, opts):
        return opts[0][0], {}          # AI가 고를 자리에 항상 첫 보기를 준다

RA.HandRead.cached = RA.no_call
rows = json.load(gzip.open(RA.DATA / "attempt.json.gz"))["attempt"]
hits, segs, units = [], 0, Counter()
for row in rows:
    rid = row["workbook_revision_id"]
    if RA.REVS.get(rid, {}).get("code") != "G13" or not (RA.RULES / str(rid)).exists():
        continue
    # ... 규칙 묶음 로드, ReportJob 생성, job.accept() ...
    for u in job.cases.units:
        b = u.get("bundle")
        if not b:
            continue
        try:
            f = ActivityFacts(job.workspace, u["case_id"], b["rule"], b["scale"]).read_events().build_segments()
            w = ActivityTreeWalk(f, b["rule"], b["scale"], FirstPick())
            w.intake()
            for s in f.segments:
                w.segment(s)
        except Exception as e:
            units["오류 " + type(e).__name__] += 1
            continue
        units[b["activity"]["id"]] += 1
        segs += len(f.segments)
        for r in w.rows:
            if "남은 조건은 다른 조각을 다뤄야" in r["who"]:
                hits.append((row["id"], b["activity"]["id"], r["seg"], r["slot"]))
    job.clear()
print("풀이 단위", dict(units), "구간", segs)
print("놓는중(새 가지)", len(hits), Counter(h[1] for h in hits))
```

**`FirstPick`.** 규칙 트리가 애매한 지점에서 AI에게 고르게 하는 자리가 있다. 여기에 AI 대신 항상 첫 보기를 주는 가짜를 꽂았다. 고른 값이 뭐든 상관없고, 트리가 그 가지에 도달했는지만 보면 되기 때문이다. 다만 첫 보기를 고정하면 그 뒤 경로가 첫 보기 쪽으로 쏠린다. 센 값은 이 가지가 이 조건에서 타는 횟수일 뿐 AI가 실제로 걷는 경로의 비율은 아니다.

**예외를 삼키되 센다.** `try/except`로 단위 하나가 터져도 전체를 멈추지 않는다. 대신 `units["오류 ..."]`에 이유별로 쌓는다. 조용히 건너뛰면 "가지가 0번 탔다"와 "돌리다 터져서 못 셌다"가 구분되지 않는다.

**가지를 찾는 방법이 문자열 매칭이라는 점.** 설명문 안의 한 구절을 찾는 방식이라, 문구를 고치면 조용히 0건이 나온다. 마음에 안 든다.

## 시연과 검증을 나누기

시연용 시나리오가 잘 도는 것과 판독·규칙이 일반적으로 맞는 것은 다른 질문이다. 시나리오 몇 개를 통과시켰다고 정확도를 말할 수 없고, 정확도 검증을 했다고 시연 시나리오가 매끄럽다는 보장도 없다. 그래서 순서를 정했다. 로컬에서 위 스크립트로 예상과 실제를 맞춰 보고, 어긋남을 처리한 시나리오만 시연에 올린다.

아직 남은 것이 있다. 행동을 분류하는 단계와 결과 유형을 분류하는 단계는 측정 대상이 다른데, 두 단계의 일치율을 같은 표에 놓으면 숫자를 비교할 수 없다. 이 둘을 어떻게 나눠 재야 하는지는 정하지 못했다. 시연 시나리오 몇 개가 `!!` 없이 통과하는지도 아직 확인하지 않았다.