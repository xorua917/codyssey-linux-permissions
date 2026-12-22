![코디세이 Linux 실습 4-1 · 파일 삭제와 접근 권한](docs/cover.svg)

# 4-1 · 파일 삭제 권한

**읽기 전용 파일도 지울 수 있을까?** Debian 13에서 `labops`가 소유한 `memo.txt`의 모드를 `444`로 고정했다. 부모 디렉터리의 쓰기 권한 하나만 바꾸자 삭제 결과가 달라졌다.

<!-- codyssey:toc:start -->
[삭제 실험](#삭제-실험) · [그룹으로 접근 나누기](#그룹으로-접근-나누기) · [실행 방법](#실행-방법) · [검증](#검증) · [보너스 실험](#보너스-실험)
<!-- codyssey:toc:end -->

## 삭제 실험

| 부모와 소유자 권한 | 파일 | `rm -f` 결과 |
| --- | --- | --- |
| `755` · `rwx` | `444` | **삭제 성공** (0) |
| `555` · `r-x` | `444` | **삭제 거부** (1) |

> 파일의 `w`는 내용을 바꿀 권한이다. `rm`은 부모 디렉터리에서 이름을 지우므로 이 실험에서는 부모의 `w`와 `x`가 함께 있어야 했다.

두 번째 시도에서는 `Permission denied`가 나온 뒤 `test -f`로 파일이 남았는지 확인했다. 마지막에 부모 모드를 `755`로 복구했다. [두 시도의 명령과 원문](evidence/session.txt#L35-L55)

## 그룹으로 접근 나누기

공유 폴더 `/srv/practice/shared`는 `2770 root:devteam`이다. 새 파일은 폴더의 그룹을 물려받는다. `devteam` 소속인 `devuser`는 파일을 만들고 읽었다. 그룹 밖의 `guestuser`는 폴더를 통과할 수 없어 파일이 `664`여도 읽기와 생성이 모두 거부됐다.

![같은 경로를 두 계정으로 읽은 결과. devuser는 team-note 출력, guestuser는 Permission denied](evidence/shared-access.png)

[공유 실험 전체](evidence/session.txt#L57-L83) · [화면의 명령과 종료값](evidence/shared-access.txt)

**인원이 늘면** 여러 경로의 ACL을 한 명씩 수정하는 대신 역할별 그룹에 가입시키고 퇴사 시 그룹에서 뺀다. 새 팀원은 소속 변경 후 다시 로그인해야 하는 불편이 있다. 이때 `777`로 풀면 외부 사용자도 이름을 지울 수 있다. 현재 `2770`도 sticky bit가 없어 구성원 사이의 삭제는 별도로 검토해야 한다.

## 실행 방법

실험 환경은 Debian 13, ext4, 일반 계정 `labops`다. 계정 생성과 실습 경로 준비는 [초기 명령](evidence/session.txt#L12-L33)을 참고한다. 아래 명령은 준비된 VM에서 현재 상태만 조회한다.

```bash
whoami
id
id devuser
id guestuser
namei -l /srv/practice/shared
stat -c '%a %U:%G %n' /srv/practice /srv/practice/shared
```

- **계정** · `whoami`로 실행자를, `id`로 기본·추가 그룹까지 확인한다. 기존 사용자는 `usermod -aG`로 다른 소속을 유지하며 추가한다. [명령별 선택 이유와 대안](docs/checklist.md#어떤-명령을-고를까)
- **재현** · 격리된 VM의 실습용 `memo.txt`만 대상으로 한다. 두 번째 시도 전 같은 이름과 모드로 다시 만든다. 일반 계정의 거부 결과를 확인하려고 삭제와 실패 시험에는 관리자 권한을 쓰지 않았다.

## 검증

| 무엇을 확인했나 | 관찰과 근거 |
| --- | --- |
| 파일과 폴더의 `rwx` | 파일 읽기·쓰기·실행과 폴더 목록·항목 변경·탐색의 차이를 [숫자 모드 표](docs/checklist.md#원래-실행의-결과-대조표)에 정리했다. |
| 같은 오류의 다른 원인 | `cat`과 `cd`는 종료 1, 직접 실행은 126이었다. `id → namei -l → stat` 순서로 확인하고 부족한 비트만 복구했다. [세 사례 재시도](docs/failure-recovery.md) |
| 프로세스 소유자 | 같은 `sleep`이라도 PID 514는 labops, 518은 root였다. `ps`로 소유자를 대조한 뒤 일반 계정의 `kill 518`이 거부되는 것을 확인했다. [시그널 시험](evidence/session.txt#L134-L149) |

[계정·권한 점검표](docs/checklist.md) · [전체 콘솔 기록](evidence/session.txt)

## 보너스 실험

`ls`, `touch`, `cd`를 두 경로에서 각각 실행했다. 각 칸은 **목록 읽기 / 생성 / 진입** 순서다.

| 계정 | `practice` | `shared` |
| --- | --- | --- |
| labops | 모두 허용 | 모두 거부 |
| devuser | 생성만 거부 | 모두 허용 |
| guestuser | 생성만 거부 | 모두 거부 |

상위 폴더의 소유자도 하위 폴더에서는 기타 사용자로 분류됐다. [여섯 조합의 오류 원문](docs/bonus.md) · [명령별 종료 코드](evidence/session.txt#L151-L247)

<details>
<summary>보너스 검증 기록 펼치기</summary>

<!-- codyssey:bonus:start -->
| 보너스 과제 | 구현과 실행 | 검증과 상태 |
| --- | --- | --- |
| `G-001` 세 계정 비교 | 두 폴더에서 접근 범위 확인 · ls · touch · cd · [bonus.md](docs/bonus.md) | VERIFIED · 일반 계정 원문·두 번의 파일 삭제·3가지 복구·6행 비교 · R-009 VERIFIED · `E-e574697f5a00494f859ac8373500e9a0` |
<!-- codyssey:bonus:end -->

</details>

---

**4-1 권한**　·　[4-2 접속](https://github.com/xorua917/codyssey-linux-server-access)　·　[4-3 관제](https://github.com/xorua917/codyssey-linux-monitor)　·　[4-4 장애](https://github.com/xorua917/codyssey-linux-incidents)
