# QR 연금 가이드 페이지 · 매월 업데이트 방법

QR코드는 **페이지 주소**를 가리킵니다. 주소와 파일 이름이 그대로면 QR은 한 번 인쇄해서 계속 쓰시면 됩니다.

## 폴더 구성 (파일 이름 절대 바꾸지 않기)

```
index.html                       ← 첫 화면 (버튼 3개)
files/account-guide.pdf          ← (2) 계좌개설 가이드
files/pension-savings-guide.pdf  ← (3) 연금저축 투자가이드  ★ 매달 교체
files/dc-irp-guide.pdf           ← (3) DC·IRP 투자가이드   ★ 매달 교체
```

(1) 연금 스마트폰 가이드는 kbox 링크라 교체할 필요 없습니다.

## 매달 할 일 (약 3분)

1. 새 달 PDF 2개의 **파일 이름을 아래처럼 바꿉니다.**
   - 연금저축 투자가이드 → `pension-savings-guide.pdf`
   - DC·IRP 투자가이드 → `dc-irp-guide.pdf`
2. GitHub 저장소 페이지 → `files` 폴더 → **Add file → Upload files** → 두 파일을 끌어다 놓기 → **Commit changes**
   (같은 이름이라 기존 파일이 자동으로 덮어써집니다.)
3. (선택) 상단 월 표시 변경: `index.html` 클릭 → 연필 아이콘(Edit) →
   `const MONTH = "2026년 12월";` 의 글자만 `"2027년 1월"`처럼 바꾸고 **Commit changes**
4. 1~5분 뒤 QR을 찍어 새 PDF가 열리는지 확인. 예전 파일이 보이면 브라우저 새로고침.

계좌개설 가이드가 바뀌면 같은 방법으로 `account-guide.pdf`만 교체하면 됩니다.

## Claude에게 맡기는 방법

이 프로젝트에 새 PDF 2개를 올리고 "QR 페이지 이번 달 PDF로 교체해줘"라고 하시면, 이름을 맞춘 파일을 만들어 드립니다. (GitHub를 Claude에 연결해 두면 업로드까지 대신 합니다.)

## 주의

- 파일 이름에 한글·공백을 넣지 마세요. 이름이 하나라도 다르면 버튼이 열리지 않습니다.
- GitHub 단일 파일 업로드 한도는 25MB입니다. (현재 PDF는 각 7MB 이하)
- 고객 배포용 자료이므로 매달 준법감시 심사필 번호가 들어간 최종본(F)인지 확인 후 교체하세요.
