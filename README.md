# econ-justice-tools

[econ-justice.tistory.com](https://econ-justice.tistory.com) 블로그에서 쓰는 **무료 인터랙티브 도구 2종**입니다.
설치·로그인·외부 라이브러리 없이 브라우저에서 바로 실행되며, 입력한 숫자는 서버로 전송·저장되지 않습니다.

- 기준일: **2026-12-30**
- 허브 페이지: https://hoguen.github.io/econ-justice-tools/

## 도구

| 도구 | 바로 열기 | 설명 |
|---|---|---|
| 대지지분·재건축 분담금 & 취득세·주담대 한도 계산기 | [redev-tax-calculator.html](https://hoguen.github.io/econ-justice-tools/redev-tax-calculator.html) | 대지지분 = 대지면적 × (내 전유면적 ÷ 전유면적 합계) · 재건축 추정 분담금 · 2026년 취득세(1~3주택·조정지역·6~9억 구간·지방교육세·농특세) · LTV 40/70% · DSR 40/50% · 스트레스 DSR · 가격별 주담대 한도 6/4/2억 |
| 2027 정책 캘린더 D-Day 보드 | [policy-dday-board.html](https://hoguen.github.io/econ-justice-tools/policy-dday-board.html) | 2026→2030 배터리·반도체·부동산·세제 핵심 일정 21개 · Asia/Seoul 기준 D-N / D-DAY / D+N 자동 계산 · 카테고리·상태 필터 · 공식 문서 출처 링크 |

## 관련 블로그 글

- [무료 계산기] 대지지분·재건축 분담금 & 취득세·주담대 한도 간편 계산기 (2026~2027 기준) — https://econ-justice.tistory.com/233
- [2027 정책 캘린더] 배터리·반도체·부동산 핵심 일정 D-Day 보드 — 새 글 (발행 후 링크 갱신 예정)
- [재건축] 대지지분과 분담금 계산방법 — https://econ-justice.tistory.com/104
- 2027 배터리·반도체 핵심 정책 일정 총정리 — https://econ-justice.tistory.com/232

## 임베드 방법

티스토리 글 HTML 편집 모드에 `<iframe>` 한 줄을 넣으면 됩니다(티스토리는 본문 `<script>`를 잘라내므로 고정 높이 + `scrolling="auto"` 사용).

```html
<iframe src="https://hoguen.github.io/econ-justice-tools/redev-tax-calculator.html"
  width="100%" height="2200" frameborder="0"
  style="width:100%;max-width:860px;min-height:1800px;border:1px solid #e2e8f0;border-radius:12px;"
  loading="lazy" scrolling="auto"
  title="대지지분·재건축 분담금 및 취득세·주담대 한도 계산기"></iframe>
```

```html
<iframe src="https://hoguen.github.io/econ-justice-tools/policy-dday-board.html"
  width="100%" height="2400" frameborder="0"
  style="width:100%;max-width:860px;min-height:1800px;border:1px solid #e2e8f0;border-radius:12px;"
  loading="lazy" scrolling="auto"
  title="2027 배터리·반도체·부동산 핵심 정책 D-Day 보드"></iframe>
```

두 도구 모두 `postMessage({type:'tool-height', height})`로 내용 높이를 부모에 알려줍니다(선택).

## 출처 · 면책

- 취득세율: 지방세법 제11조·제13조의2·제151조, 농어촌특별세법 제4조·제5조 (2026-07-01 시행분)
- 대출 규제: 금융위원회 「부동산 시장 안정을 위한 금융 종합대책」(2026-08-13)
- 공급·정비사업: 국토교통부 「주택 신속공급 방안」(2026-08-13)
- 정책 일정: 미국 Federal Register·Congress.gov·GovInfo, 중국 재정부, 국회 통과 법안 등 각 카드의 출처 링크 참조

이 도구들은 공개 자료를 바탕으로 만든 **참고용 추정 도구**입니다. 실제 세액·대출 한도·분담금·정책 일정은 개별 요건과 관할 기관·금융기관 심사에 따라 달라질 수 있으므로, 계약·대출·투자 판단 전에 공식 원문과 담당 기관에서 최종 확인하세요. 종목 추천이나 매수·매도 판단은 제공하지 않습니다.
