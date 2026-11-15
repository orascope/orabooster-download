# OraBooster 다운로드

OraBooster 는 Oracle 데이터베이스 성능 진단·튜닝 도구입니다 (Windows, 64비트).
이 저장소는 설치 파일을 내려받는 곳이며, 프로그램 소스는 들어 있지 않습니다.

## 내려받기

**[최신 버전 받기](https://github.com/orascope/orabooster-download/releases/latest)**

| 파일 | 용도 |
|---|---|
| `OraBooster_setup_<버전>_x64.exe` | 설치 프로그램 (권장) |
| `OraBooster_<버전>_x64.zip` | 압축 파일. 원하는 폴더에 풀어 `OraBooster.exe` 실행 |

릴리즈 페이지 아래쪽의 "Source code" 링크는 GitHub 가 자동으로 붙이는 것으로, 이 안내문만 들어 있습니다.

## 설치 조건

- 64비트 Windows 10 / Windows Server 2012 R2 이상
- .NET 과 Oracle Client 를 따로 설치할 필요가 없습니다 (프로그램에 포함)
- 접속 대상: Oracle 11g ~ 26ai

## 설치

1. 설치 프로그램을 실행합니다. 기본 설치 폴더는 `C:\Program Files\OraBooster` 입니다.
2. 처음 실행하면 평가판으로 시작합니다 (첫 실행일부터 6개월, 모든 기능 사용 가능).
3. 정품 등록은 프로그램의 등록 메뉴에서 합니다.

### 이전 버전(3.10.1 이하)을 쓰고 있었다면

이전 버전은 `C:\Program Files\OraScope.Net` 에 설치되어 있고, 새 버전은 다른 폴더에 따로 설치됩니다.
설정은 자동으로 옮겨지지 않으므로, 이전 폴더의 아래 항목을 새 폴더로 복사하세요.

- `orascope.lic` (라이선스), `orascope.dbs` (접속 목록)
- `SQB_DIR` (My SQLs), `TNS_ADMIN`, `SQLPLUS_WORK`

## 파일 확인 (선택)

각 릴리즈 설명에 파일의 SHA-256 값이 적혀 있습니다. PowerShell 에서 다음으로 비교할 수 있습니다.

```powershell
Get-FileHash .\OraBooster_setup_3.10.2_x64.exe -Algorithm SHA256
```

## 문의

<http://www.orascope.net>

---

OraBooster is a diagnostics and tuning tool for Oracle Database (Windows x64).
This repository only hosts the installer downloads; it contains no source code.
Get the latest version from the [Releases](https://github.com/orascope/orabooster-download/releases/latest) page.

Copyright © 2009-2026 OraScope Co.,Ltd. All rights reserved.
