# 계정과 권한 점검표

Debian 13 VM에서 `labops`로 시작했다. `sudo`는 계정·그룹 생성, 시스템 경로 준비, 다른 실행 계정 선택에 사용했다. 파일 삭제와 세 가지 실패 시험은 일반 계정 권한으로 실행했다.

## 왜 그룹으로 관리했나

[생성 기록과 id 원문](../evidence/session.txt)의 USERS 구간에서 `sudo groupadd devteam` 실행 후 두 계정을 만들었다. 생성 명령은 의도한 설정이고, 아래 소속은 `id`에서 확인한 결과다.

| 생성 명령 | UID · 기본 그룹 | 추가 그룹 |
|---|---|---|
| `sudo useradd -m -U -s /bin/bash -G devteam devuser` | 1001 · devuser(1002) | devteam(1001) |
| `sudo useradd -m -U -s /bin/bash guestuser` | 1002 · guestuser(1003) | 없음 |

두 계정일 때는 경로마다 사용자 ACL을 지정해도 관리할 만하다. 100명이 여러 폴더를 함께 쓰면 입사·이동·퇴사 때마다 각 폴더와 기존 파일에서 예외를 찾아야 한다. 한 곳만 빼먹어도 이전 팀의 접근권이 남는다. 공통 경로에 `devteam` 권한을 먼저 정하면 이후 같은 역할의 구성원은 그룹 명단에서 한 번씩 관리한다. 읽기 전용처럼 역할이 다른 사람은 쓰기 그룹에 넣지 않고 별도 그룹이나 ACL로 분리한다.

### 어떤 명령을 고를까

| 작업 | 실습에서 선택한 이유 | 대체 방법과 차이 |
|---|---|---|
| 가입·회수 | 신규 계정이라 `useradd -G`로 만들면서 가입시켰다. | 기존 계정은 `sudo usermod -aG devteam devuser`로 다른 추가 그룹을 유지한다. `-G`만 쓰면 목록을 교체한다. 한 그룹만 다룰 때는 `sudo gpasswd -a devuser devteam`으로 추가하거나 `sudo gpasswd -d devuser devteam`으로 뺀다. |
| 확인 | `id devuser`로 등록된 기본·추가 그룹까지 대조했다. | `whoami`는 실행 사용자 이름만 보여 준다. 변경 후 다시 로그인해 인자 없는 `id`로 새 세션의 소속을 본다. 기존 프로세스와 이미 열린 파일은 별도로 확인한다. |
| 공유 경로 | `sudo install -d -o root -g devteam -m 2770 /srv/practice/shared`로 소유권과 모드를 함께 지정했다. | `mkdir` → `chown root:devteam` → `chmod 2770` 순으로도 설정할 수 있다. 이때는 중간 단계의 권한과 명령별 성공 여부도 확인한다. |
| 복구 | `chmod u+x run.sh`로 빠진 비트만 켰다. | `chmod 700 run.sh`도 이 파일의 600을 700으로 바꾸지만 기존 그룹·기타 권한까지 덮어쓴다. |

[usermod(8)의 추가 그룹 동작](https://man7.org/linux/man-pages/man8/usermod.8.html)

## 권한 제한의 효과와 비용

`2770 root:devteam`의 기타 권한은 `---`다. `guestuser`는 경로를 탐색할 수 없어 `note.txt` 자체가 664여도 `cat`과 `touch` 모두 `Permission denied`였다. `devuser`는 파일을 만들고 `team-note`를 읽었다. 앞의 2는 새 파일의 그룹 상속을 정하며 파일의 쓰기 권한까지 보장하지 않는다.

![공유 경로의 권한과 두 계정의 읽기 결과](../evidence/shared-access.png)

[재확인 출력](../evidence/shared-access.txt)의 종료 1은 마지막 guestuser 명령의 결과다. 비구성원의 열람·생성을 막는 대신 새 팀원도 가입과 세션 갱신 전까지 일을 시작할 수 없다. 이때 `777`로 풀면 외부 계정에도 이름을 만들거나 지울 권한까지 준다. 이는 예상 위험이며 실습에서 777을 적용하지 않았다.

**과다 권한을 실제로 확인한 지점**은 `memo.txt`다. 파일 쓰기는 내용을 바꾸고, 부모의 쓰기와 탐색은 이름을 추가하거나 지운다. 같은 444 파일이 부모 755에서는 소유자 labops에게 삭제됐고 555에서는 남았다. 555는 정상 생성·이름 변경도 막는다. 공동 편집 폴더 2770에도 sticky bit가 없으므로 다른 구성원의 이름 삭제까지 허용할지 검토해야 한다. `namei -l`로 상위 경로를, `stat`로 파일과 부모를 함께 확인한다.

`sudo -u`는 시험 주체를 바꿀 때만 썼다. root로 읽기·실행·진입·삭제를 시험하면 일반 계정이 실제로 막히는 지점을 놓칠 수 있다. 같은 `sleep`도 PID 514와 518의 소유자가 달라 `ps`로 먼저 대조했다. 일반 사용자가 다른 계정의 작업을 종료할 수 있는지 보려면 `kill`도 그 사용자가 실행해야 한다.

## 원래 실행의 결과 대조표

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| 그룹과 계정 전환 | `id devuser`, `id guestuser`, `sudo -u devuser whoami`, `sudo -u guestuser whoami` | `devuser`의 추가 그룹에 `devteam`이 있고 `guestuser`는 자기 그룹에만 속했다. 두 번의 `whoami`는 각각 선택한 계정 이름을 출력했다. |
| 첫 번째 삭제 | `stat -c "%a %U %n" . memo.txt`, `rm -f memo.txt`, `test ! -e memo.txt` | 부모 `755 labops`, 파일 `444 labops`. 종료 0, `memo.txt absent`. |
| 두 번째 삭제 | 같은 이름·권한으로 재생성 → `chmod 555 .` → `rm -f /srv/practice/memo.txt` → `test -f` | 종료 1, `rm: cannot remove '/srv/practice/memo.txt': Permission denied`. 파일이 남았다. 부모를 `755`로 복구했다. |
| 공유 자료 | `stat -c "%a %U:%G %n" /srv/practice/shared`, 각 계정의 `cat`·`touch` | `2770 root:devteam`. 구성원은 쓰고 `team-note`를 읽었다. 비구성원은 읽기와 생성이 모두 거절됐다. 맨 앞의 2는 새 파일이 디렉터리의 그룹을 물려받게 한다. |
| 실행 주체 | `ps -o user:20,pid,comm -p 514,518`; 일반 계정에서 `kill 518` | `labops 514 sleep`, `root 518 sleep`. 일반 사용자의 root 프로세스 종료 요청은 `Operation not permitted`였다. 두 실습 프로세스는 각각 소유자 권한으로 정리했다. |

| 대상 | r (4) | w (2) | x (1) | 실측 모드 |
|---|---|---|---|---|
| 파일 | 내용 읽기 | 내용 쓰기 | 경로를 명령으로 직접 실행 | `444`는 세 부류 모두 읽기만 가능. `run.sh`는 소유자 `600 → 700`에서 실행 성공. |
| 디렉터리 | 항목 이름 열람 | 진입권과 함께 이름 추가·삭제·변경 | 디렉터리 진입, 이름을 알고 있는 하위 경로 탐색 | `555`는 모두 열람·탐색, 쓰기 없음. `755`는 소유자에게 쓰기 추가. |

`rm`은 부모 디렉터리에서 이름을 지운다. 두 번 모두 파일 내용의 쓰기 권한은 없었고, 부모의 탐색 권한은 있었다. 같은 소유자에게 부모 쓰기까지 허용한 첫 번째 경우에만 이름이 없어졌다. [Linux unlink(2)](https://man7.org/linux/man-pages/man2/unlink.2.html)

```text
$ cd /srv/practice && touch memo.txt && chmod 444 memo.txt && stat -c "%a %U %n" . memo.txt && rm -f memo.txt && test ! -e memo.txt && echo "memo.txt absent"
755 labops .
444 labops memo.txt
memo.txt absent
[exit 0]

$ cd /srv/practice && touch memo.txt && chmod 444 memo.txt && chmod 555 . && stat -c "%a %U %n" . memo.txt
555 labops .
444 labops memo.txt
[exit 0]

$ rm -f /srv/practice/memo.txt
rm: cannot remove '/srv/practice/memo.txt': Permission denied
[exit 1]

$ test -f /srv/practice/memo.txt && echo "memo.txt present"; chmod 755 /srv/practice && stat -c "%a %n" /srv/practice
memo.txt present
755 /srv/practice
[exit 0]
```

계정 생성 명령, 실제 그룹 번호 및 공유 디렉터리의 읽기·쓰기 출력은 전체 기록의 `USERS`, `GROUP`, `PROCESS`에 있다. [실행 기록](../evidence/session.txt)

<details>
<summary>계정 전환·공유 디렉터리·프로세스 확인</summary>

```text
$ sudo groupadd devteam && sudo useradd -m -U -s /bin/bash -G devteam devuser && sudo useradd -m -U -s /bin/bash guestuser
[exit 0]

$ id labops; id devuser; id guestuser; sudo -u devuser whoami; sudo -u guestuser whoami
uid=1000(labops) gid=1000(labops) groups=1000(labops)
uid=1001(devuser) gid=1002(devuser) groups=1002(devuser),1001(devteam)
uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)
devuser
guestuser
[exit 0]

$ sudo mkdir /srv/practice && sudo chown labops:labops /srv/practice && chmod 755 /srv/practice
[exit 0]
```

```text
$ sudo install -d -o root -g devteam -m 2770 /srv/practice/shared; stat -c "%A %a %U:%G %n" /srv/practice/shared
drwxrws--- 2770 root:devteam /srv/practice/shared
[exit 0]

$ sudo -u devuser sh -c "echo team-note > /srv/practice/shared/note.txt && cat /srv/practice/shared/note.txt"
team-note
[exit 0]

$ sudo -u guestuser cat /srv/practice/shared/note.txt
cat: /srv/practice/shared/note.txt: Permission denied
[exit 1]

$ sudo -u guestuser touch /srv/practice/shared/guest.txt
touch: cannot touch '/srv/practice/shared/guest.txt': Permission denied
[exit 1]

$ sudo -u devuser ls -l /srv/practice/shared
total 4
-rw-rw-r-- 1 devuser devteam 10 Dec 17 12:44 note.txt
[exit 0]
```

```text
$ ps -o user:20,pid,comm -p 514,518
USER                   PID COMMAND
labops                 514 sleep
root                   518 sleep
[exit 0]

$ kill 518
bash: line 1: kill: (518) - Operation not permitted
[exit 1]

$ kill 514 && sudo kill 518
[exit 0]
```

</details>
