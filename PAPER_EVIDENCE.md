# PAPER_EVIDENCE.md — 수치 근거 (재계산 확정, 2026-11-29)

> 재계산 방법: `eval_out/<dir>/.../val_unseen*.json`의 per-episode `success`를, obs100 **91-episode
> BLOCKING 집합**(`navila_test/NaVILA/evaluation/results/obs100_verify/summary.csv`, verdict=BLOCKING,
> n=91)으로 제한하여 SR=succ/91 산출. 모든 SR은 **동일 91 에피소드**에서 비교(조건 혼합 없음).
> 코드/결과 무수정, GPU 실험 없음, 집계는 읽기만.

---

## A. Setup (검증)
- **sub500**: R2R VLN-CE / val_unseen / 500ep(91+409) / box 0.4×1.2×0.4m / detour[1.05,3.0] / 성공 3.0m.
  출처 `changevln-work/handover.md:99–151`.
- **obs100/appearance/mesh**: 동일 R2R val_unseen의 **91-episode BLOCKING** 서브셋(장애물이 실제로 경로를
  막는 에피소드). 출처 `results/obs100_verify/summary.csv` (BLOCKING n=91).
- Seeds: 미명시 `[TODO: VERIFY]`.

## B. Obstacle Appearance — brightness (검증, inverted-U)
| 외형 | SR | succ/91 | 원본 dir | 상태 |
|------|-----|---------|----------|------|
| Black (기본 box) | **7.7%** | 7/91 | `eval_out/obs100_base` | ✅ |
| Mid-gray (peak) | **18.7%** | 17/91 | `eval_out/obs100_boxrecolor_base` | ✅ |
| Light-gray | 12.1% | 11/91 | `[TODO: VERIFY dir]` (12.1%=11/91 다수 존재; 후보 `bright200`) | 🔶 |
- **McNemar (black 7.7% vs mid-gray 18.7%, paired n=91)**: 불일치 b=1(black만)·c=11(gray만), **exact 2-sided p=0.0063 (<0.05)** → appearance 효과 유의. (재계산)
- inverted-U: mid-gray(18.7) > black(7.7, 유의) 및 > light-gray(12.1). ✅(peak 확정) / light-gray 지점 dir 🔶.

## C. Object meshes — 17종 범위 (검증)
- `eval_out/realobj_*` = 물체별 baseline. **최소 sofa 3.3%(3/91) ~ 최대 cabinet 51.6%(47/91)** → Abstract "3.3–51.6%" ✅.
- 확인된 distinct 물체(baseline): sofa 3.3, bike 12.1, snchair 25.3, bin 26.4, fabriccube 28.6, stool 30.8,
  bag 31.9, chair 35.2, plant 39.6, bottle 42.9, armchair 44.0, umbrella 45.1, snprinter 46.2,
  bookshelf 48.4, **cabinet 51.6** (15종 명확; "17"은 `[TODO: VERIFY 정확한 집합]`).

## D. Per-condition fusion (검증) — baseline은 **조건별**, 혼합 금지
### Gray box (baseline 18.7%, n=91)
| method | SR | succ/91 | dir |
|--------|-----|---------|-----|
| Baseline | 18.7 | 17/91 | obs100_boxrecolor_base |
| VLM 추가 | 16.5 | 15/91 | gray_vlm_append |
| Chain 유지 | 12.1 | 11/91 | gray_winkeep / gray_design / gray_terse / gray_chain_vlm |
| Chain + 패치 | 9.9 | 9/91 | gray_chain_patch |
→ **모든 개입이 baseline(18.7) 미만** (= "none exceeds").

### Cabinet (baseline 51.6%, n=91)
| method | SR | succ/91 | dir |
|--------|-----|---------|-----|
| Baseline | 51.6 | 47/91 | realobj_cabinet |
| Chain 유지 | 45.1 | 41/91 | cabinet_window_keep |
| Chain 교체 | 26.4 | 24/91 | cabinet_window_ctx |
→ **모든 개입이 baseline(51.6) 미만**.

### Black box (baseline 7.7%, obs100) — **예외**
Base 7.7 / G3-C 14.3(obs100_g3c) / BEACON 12.1(obs100_beacon) → 일부 개입이 **최저 baseline을 소폭 상회**(여전히 clean 58% 대비 크게 낮음). 출처 `results/obs100/metrics.csv` + 재계산.

## E. Clean / scale baselines (검증, 참고)
- Clean(무장애물) ≈ **58.2%** (obs100_clean_traj 53/91), OAP-clean 54.9%. Base-clean run `navila-llama3-8b-8f` 57.1%.
- sub500 Base **19.80%**(99/500) / OAP **20.80%**(104/500), McNemar **p=0.661(N.S.)** — handover.md:152,163.

## F. NOT yet verified (→ `[TODO: VERIFY]` 유지)
- Wrong-room voluntary STOP 정확%(기록 80~96%)·분모·조건: **미재계산**(trajectory/stop-위치 분석 필요; `*_bed` 25ep 디렉터리 관련).
- Detour-instruction compliance 10–17%·분모: 미재계산.
- Light-gray baseline 정확 dir / 17-mesh 정확 집합 / 23-variant 전체 enumeration / seeds.

---

## G. D1–D5 해결 상태
- **D1 해결 ✅**: appearance는 **독립 실험**(자체 baseline dir: black=obs100_base 7.7, mid-gray=obs100_boxrecolor_base 18.7). obs100 방법 수치와의 일치는 **black이 기본 box**이기 때문 — 혼동 아님.
- **D2 해결 ✅(재프레임)**: baseline은 **조건별**. gray(18.7)·cabinet(51.6)에서 **모든 개입이 baseline 미만** → "none exceeds" 성립. black(7.7, 최저)에서만 일부 개입이 소폭 상회(clean 58% 대비 여전히 낮음). → **조건별 baseline으로 서술하면 모순 아님**.
- **D3 유지(분리)**: sub500 Base 19.8%(500ep) ≠ appearance/obs100 Base 7.7%(black,91ep). 다른 설정 — 혼합 금지.
- **D4 미해결 🔶**: wrong-room 80~96%·detour 10–17% 재검증 필요(다음 pass).
- **D5 해결 ✅(appearance)**: appearance McNemar black vs mid-gray **p=0.0063<0.05** 재계산 확인. (sub500 Base-vs-OAP p=0.661은 별개, N.S.)

## H. D4 재검증 (2026-11-29) — wrong-room/detour: 원본 집계 미발견
- **Wrong-room voluntary STOP**: primary 집계 파일 **없음**. `eval_out/STATE.md`는 failure taxonomy(wrong_heading/no_progress/premature STOP)와 개별 사례만(예: ep13 49step 조기 STOP vs 성공 181step). "80%" 분모·조건 없음. autoresearch(SP-003 proposal·status.md)는 **"80~96%" 범위**로 인용(원본 아님). → `[TODO: VERIFY]`. **Abstract 수정 방향**: 단일 "80%" 대신 "대부분 조기·자발적 종료"(질적) 또는 범위 "80~96%" 명시.
- **Detour compliance 10–17%**: 어떤 primary 파일에서도 **미발견** → `[TODO: VERIFY]`. 미확인 시 본문서 수치 제거.
- **Light-gray baseline dir**: 미확정(후보 `bright160`/`bright200`=12.1%). → `[TODO: VERIFY]`.
- **Object mesh 수**: **15 distinct 확인**(`realobj_*`, plant_smoke 제외) vs Abstract **17** → **불일치**. 범위 3.3–51.6%는 확정. **수정 방향**: "15 meshes" 사용 또는 17 구성(박스 외형 포함 여부) 확인.
- **23-variant enumeration**: fusion 관련 dir >23개 산재, 정확 8/6/4/5 집합 미확정 → `[TODO: VERIFY]`. 4개 계열(observation injection/LoRA/VLM correction/text chaining)은 확인.

**최종 근거검증 종료**: 확정값은 B~F·D1·D2·D5. 미확정은 D4(wrong-room/detour)·light-gray dir·mesh=17·23-grid.
