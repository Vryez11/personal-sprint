# Personal Sprint

지속적인 성장과 결과물 중심 학습을 위한 개인 스프린트 저장소입니다.

단순히 공부한 내용을 기록하는 것이 아니라,
실제 결과물과 회고를 기반으로 성장 흐름을 추적하는 것을 목표로 합니다.

---

## Sprints

```mermaid
gantt
    title Personal Sprint Timeline
    dateFormat YYYY-MM-DD
    axisFormat %m.%d
    section Sprint 01
    기본기 마스터 :active, s1, 2026-05-26, 2026-06-07
    section Sprint 02
    심화 마무리 :active, s2, 2026-06-08, 2026-06-21
    section Sprint 03
    습관 형성 :active, s3, 2026-06-22, 2026-07-05
    section Sprint 04
    정규 시작 :active, s4, 2026-07-06, 2026-07-19
    section Sprint 05
    개발 발바닥 :active, s5, 2026-07-20, 2026-08-02
    section Sprint 06
    다음 스텝업 :active, s6, 2026-08-03, 2026-08-16
    section Sprint 07
    채우기 :active, s7, 2026-08-24, 2026-09-06
    section Sprint 08
    깊이 다이브 :active, s8, 2026-09-07, 2026-09-20
    section Sprint 09
    응용 :active, s9, 2026-10-01, 2026-10-14
    section Sprint 10
    실전 :active, s10, 2026-10-15, 2026-10-28
    section Sprint 11
    심화 :active, s11, 2026-10-29, 2026-11-11
    section Sprint 12
    마무리 :active, s12, 2026-11-13, 2026-11-26
    section Sprint 13
    준비 :active, s13, 2026-11-28, 2026-12-11
    section Sprint 14
    새로운 시작 :active, s14, 2026-12-16, 2026-12-29
```

| #                  | 기간                 | 목표 (한 줄)  | 회고                                |
|--------------------|--------------------|-----------|-----------------------------------|
| [01](./sprint-01/) | 2026.05.25 – 06.07 | _기본기 마스터_ | [→](./sprint-01/retrospective.md) |
| [02](./sprint-02)  | 2026.06.08 – 06.21 | _심화 마무리_  | [→](./sprint-02/retrospective.md) |
| [03](./sprint-03)  | 2026.06.22 - 07.05 | _습관 형성_   | [→](./sprint-03/retrospective.md) |
| [04](./sprint-04)  | 2026.07.06 - 07.19 | _정규 시작_   | [→](./sprint-04/retrospective.md) |
| [05](./sprint-05)  | 2026.07.20 - 08.02 | _개발 발바닥_  | [→](./sprint-05/retrospective.md) |
| [06](./sprint-06)  | 2026.08.03 - 08.16 | _다음 스텝업_  | [→](./sprint-06/retrospective.md) |
| [07](./sprint-07)  | 2026.08.24 - 09.06 | _채우기_     | [→](./sprint-07/retrospective.md) |
| [08](./sprint-08)  | 2026.09.07 - 09.20 | _깊이 다이브_  | [→](./sprint-08/retrospective.md) |
| [09](./sprint-09)  | 2026.10.01 - 10.14 | _응용_      | [→](./sprint-09/retrospective.md) |
| [10](./sprint-10)  | 2026.10.15 - 10.28 | _실전_      | [→](./sprint-10/retrospective.md) |
| [11](./sprint-11)  | 2026.10.29 - 11.11 | _심화_      | [→](./sprint-11/retrospective.md) |
| [12](./sprint-12)  | 2026.11.13 - 11.26 | _마무리_     | [→](./sprint-12/retrospective.md) |
| [13](./sprint-13)  | 2026.11.28 - 12.11 | _준비_      | [→](./sprint-13/retrospective.md) |
| [14](./sprint-14)  | 2026.12.16 - 12.29 | _새로운 시작_      | [→](./sprint-14/retrospective.md) |

> 각 Sprint의 실제 코드/산출물은 별도 Repository에서 관리하고, 여기선 **링크만** 겁니다.

---

## Structure

```text
personal-sprint/
├── README.md            # 이 파일 — 전체 인덱스 (Sprints 표)
└── sprint-NN/
    ├── README.md        # 목표 / 진행 내용 / 결과물·학습 링크
    └── retrospective.md # 회고 (직접 작성)
```

---

## Templates

각 링크는 **집이 하나**입니다. 같은 링크를 두 파일에 중복해서 달지 않습니다.

### `sprint-NN/README.md`

```md
# Sprint NN

기간: YYYY.MM.DD ~ YYYY.MM.DD

## Goals
- 

## Progress

| DD | DD | DD | DD | DD | DD |
|:--:|:--:|:--:|:--:|:--:|:--:|
| ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

## Daily Log
하루 한 줄. 결과물은 커밋/PR/repo 링크로. (긴 회고는 retrospective.md에)

| 날짜  | 한 일          | 결과물 |
|-------|----------------|--------|
| MM.DD |                |        |

## Results
스프린트 종료 시, 핵심 산출물만 요약.

## Learned
- 

## Related Links
- GitHub:
- Notion (학습 노트):

> 회고는 [retrospective.md](./retrospective.md) 참고
```

### `sprint-NN/retrospective.md`

```md
# Sprint NN 회고

- 잘한 점:
- 부족했던 점:
- 다음 Sprint 개선 사항:
- 한 줄 정리:
```
