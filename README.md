# 노벨상 명언 수첩

한국 전통 나전칠기 감성을 바탕으로 만든 카드형 명언 수첩 웹앱입니다.

검은 옻칠 배경, 자개빛 청록/보라/진주색 광택, 금빛 장식선, 꽃가지와 나비, 파도 문양을 사용해 노벨상 수상자들의 명언을 한 장씩 넘겨볼 수 있도록 구성했습니다.

## 프로젝트 개요

- 프로젝트명: 노벨상 명언 수첩
- 컨셉: Korean traditional mother-of-pearl lacquerware, najeonchilgi
- 목적: 노벨상 수상자들의 생각을 차분하고 고급스러운 수첩 UI로 감상
- 구현 방식: `index.html` 하나로 완성한 싱글 파일 웹앱
- 사용 기술: HTML, CSS, JavaScript
- 외부 라이브러리: 없음

## 주요 기능

- 노벨상 수상자 명언을 카드 형태로 한 개씩 표시
- 이전 / 다음 / 랜덤 명언 버튼 제공
- 좌우 방향키로 카드 이동 가능
- 현재 카드 번호와 페이지 점 표시
- 카드 전환 시 fade / slide 애니메이션 적용
- 모바일에서도 보기 좋은 반응형 레이아웃
- 명언 데이터는 JavaScript `quotes` 배열에서 관리

## 디자인 특징

- 짙은 흑색과 남색 기반의 옻칠 배경
- 금빛 이중 테두리 카드
- 자개 느낌의 청록, 보라, 진주색 장식
- 나비, 꽃가지, 파도 문양을 CSS로 표현
- 원형 초상 메달과 보석 단추 느낌의 컨트롤 버튼
- 레퍼런스 이미지의 “명언 수첩” 앱 화면에 맞춘 중앙 집중형 레이아웃

## 명언 데이터 구조

명언은 `index.html` 내부의 `quotes` 배열에서 관리합니다.

```js
{
  quote: "삶에서 두려워할 것은 아무것도 없다. 다만 이해해야 할 뿐이다.",
  name: "마리 퀴리",
  originalName: "Marie Curie",
  year: "1903, 1911",
  prize: "물리학상, 화학상",
  description: "방사능 연구로 과학의 지평을 바꾼 두 차례의 노벨상 수상자.",
  source: ""
}
```

`source` 필드는 추후 검증된 원문 출처, 연설문, 저서, 공식 사이트 링크 등을 넣기 위한 자리입니다.

## 포함된 수상자 예시

- Marie Curie
- Albert Einstein
- Martin Luther King Jr.
- Rabindranath Tagore
- Nelson Mandela
- Malala Yousafzai
- Richard Feynman
- Ernest Hemingway
- Toni Morrison
- Mother Teresa

## 파일 구조

```text
goorm_20260526/
├── index.html
└── README.md
```

## 실행 방법

브라우저에서 `index.html` 파일을 직접 열면 실행됩니다.

로컬 서버로 확인하려면 아래 명령을 사용할 수 있습니다.

```bash
python3 -m http.server 8765
```

이후 브라우저에서 아래 주소로 접속합니다.

```text
http://localhost:8765/index.html
```

## 주의사항

마크다운 자료의 명언은 한국어로 자연스럽게 번역된 예시입니다. 실제 서비스나 공개 배포용 콘텐츠로 사용할 경우 노벨상 공식 사이트, 수상 연설문, 저서, 공식 인터뷰 등에서 원문과 출처를 검증하는 것을 권장합니다.
