# PAPER_TODO.md — 제출용 본문서 제거한 TODO/PENDING 관리 (2026-11-29)

> 본문(main.tex)에는 TODO/PENDING 마킹을 두지 않는다. 미검증·미완 항목은 여기서 관리하고,
> main.tex에서는 Limitations and Future Work에 산문으로만 반영한다. 근거 상세는 PAPER_EVIDENCE.md.

## A. 제출 전 필수 (Submission-critical)
1. **참고문헌 서지정보 검증** (`references.bib`): `navila`/`navid`/`instructnav`의 title·authors·venue·year를 원본에서 확인(`% [VERIFY]` 표시 필드). 허위 생성 금지. R2R/VLN-CE/RxR/Habitat/LoRA는 정규 서지.
2. **공식 템플릿 적용**: 수업 지정 LaTeX 템플릿 또는 CoRL 2024 공식 스타일(corl2024.sty)로 `\documentclass` 교체. 현재는 article 기반 개선 레이아웃.
3. **Figure 1 실제 프레임 삽입**: `imgph` 자리표시를 실제 프레임으로 교체 —
   성공 `eval_out/realobj_cabinet/.../videos/episode=165-ckpt=0-spl=1.00.mp4`,
   실패 `.../episode=419-ckpt=0-spl=0.00.mp4` 에서 프레임 추출(기존 영상만 사용).
4. **Object mesh 수 통일**: 본문 "3.3–51.6%(sofa–cabinet)"는 확정. Abstract의 "17 meshes"는 실측 **15종** → 본문/표기 일원화(15로 수정 또는 17 구성 확인).
5. **Author/affiliation** 기입.

## B. 추가 검증 시 본문 보강 (검증되면 반영, 아니면 Limitations 유지)
- **Light-gray baseline 원본 dir**(현재 값 12.1 사용, inverted-U는 "tentative"로 서술). 후보 `bright160`/`bright200`.
- **Wrong-room termination 집계 %·분모·조건**(기록 80~96%, primary 집계 없음) → 확정 시 Failure/표 추가.
- **Detour-instruction compliance**(10–17%, primary 미발견) → 확정 시 반영, 아니면 미기재.
- **23-variant 전체 enumeration**(8/6/4/5) 및 각 조건 → 확정 시 fusion 표 확장.
- **Setup**: seeds, clean/원논문 reproduction 수치.

## C. 향후 연구 (Future work — Limitations에 명시, 제출 초안 결과 불필요)
- **Dynamic Subgoal Revision 성능 평가**(SP-003 진행 중): detector 연결 → 충분한 step budget으로 verifier/replan 발화 → static/oracle 대비 3-arm 비교. **미검증 성능 주장 없음.**
- **Ablation**(static↔dynamic / ±landmark verification / ±visual grounding): 미실행 — 결과 생성 금지.

## D. 검증 완료 (본문 반영됨, 참고)
appearance 7.7/18.7/12.1 + McNemar p=0.0063 · mesh 3.3–51.6 · 조건별 fusion(gray/cabinet) · sub500 Base 19.80/OAP 20.80 p=0.661 · clean≈58% · 조기 STOP 질적 관찰. (출처: PAPER_EVIDENCE.md)
