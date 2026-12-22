# Linux

## 운영체제(OS)
- 하드웨어를 관리하고, 프로그램이 하드웨어를 쓸 수 있게 중간에서 연결하는 소프트웨어

![alt text](image-35.png)

## 리눅스의 개념
- 오픈소스 운영체제. 엄밀히는 **커널**만 리눅스
- 리누스 토르발스가 개발. GNU 도구와 결합해 `GNU/Linux`

## 배포판: 커널 + 소프트웨어
- Debian 계열: Debian, Ubuntu
- Red Hat 계열: RHEL, Fedora, Rocky, AlmaLinux

## 구성
- 커널: 프로세스·메모리·파일·장치 관리
- 셸: 명령어를 해석해 실행 (bash)
- 유틸리티: 작업용 프로그램 (`ls`, `cp`, `grep`)
- 시스템 콜: 프로그램이 커널에 기능을 요청하는 통로

![alt text](image-34.png)

## 리눅스의 기본 특징

1. 최고 관리자 계정 `root`
   - 시스템의 모든 것을 바꿀 수 있는 계정(super-user)
2. 대소문자 구분(case-sensitive)  
   - 파일명이든 명령어든 대소문자 구분을 함.

## 리눅스 접속 유형
| 유형 | 설명 |
|---|---|
| 콘솔(Console) | 모니터를 연결해 직접 접속. VM은 자체 콘솔 제공 |
| 원격(Remote) | 네트워크로 접속. **실무에서 주로 사용** |

## SSH 원격 접속
- **SSH(Secure Shell)**: 암호화된 원격 접속 방식 (기본 포트 `22`)
  - GUI가 아닌 **커맨드라인**으로 접속
  - 대상 리눅스에서 **SSH 서버(`sshd`)**가 실행 중이어야 함

`ssh 사용자명@IP주소` (예: `ssh user@192.168.0.10`)

| 내 PC | 접속 도구 |
|---|---|
| Windows 10 이상 | 내장 `ssh` (명령 프롬프트·PowerShell) |
| 구버전 Windows | PuTTY |
| macOS / Linux | 터미널의 `ssh` |

# 셸(Shell)
- 명령어를 해석해서 실행하는 프로그램
- `sh`는 POSIX 표준을 준수한 기본 셸
- `bash`는 `sh`를 개선한 확장 셸(Bourne shell)
- 셸의 종류에 따라 호환되는 문법이 다를 수 있어 주의

## 셸 프롬프트
- 터미널에서 명령을 입력하는 입력창
- 형식: `[사용자명@호스트명 현재경로]기호`

| 기호 | 의미 |
|---|---|
| `#` | root(관리자) |
| `$` | 일반 사용자 |

## 시스템 확인 명령어
| 명령어 | 기능 |
|---|---|
| `date` | 현재 날짜·시간 |
| `cal` | 달력 |
| `exit` | 터미널 세션 종료 |
| `reset` | 터미널 화면·설정 초기화 |

```bash
date # 현재 날짜 및 시간
cal # 달력 출력
reset        # 화면이 깨졌을 때
exit         # 세션 종료
```

## 명령어 기본 형식
`command [options] [arguments]`

- 짧은 옵션: `-` 한 개 (`ls -l`), 여러 개 묶기 가능 (`ls -lt`)
- 긴 옵션: `--` 두 개 (`ls --reverse`)

## 디렉터리 구조
- 리눅스는 **계층적 디렉터리 구조**(트리)
- 최상위 `/` 가 **루트 디렉터리**
- 저장 장치가 몇 개든 **파일 시스템 트리는 하나**
- 용어: 상위(parent) 디렉터리 / 하위 디렉터리 / 형제 디렉터리(같은 level) / 작업 디렉터리(현재 위치)
- **홈 디렉터리**: 사용자마다 하나씩 주어지는 개인 작업 공간

### 2가지 경로표현법
| 구분 | 시작 | 예 |
|---|---|---|
| 절대 경로 | `/`(루트로 시작) | `/usr/bin` (루트 → usr → bin) |
| 상대 경로 | 작업 디렉터리 | `./file`, `../file` |

- `.` = 현재 디렉터리, `..` = 상위 디렉터리
- `./` 는 대부분 생략 가능

## 리눅스의 탐색 명령어

### pwd, cd
```bash
pwd              # 현재 작업 디렉터리 출력
cd /usr/bin      # 절대 경로로 이동
cd ..            # 상위 디렉터리로
cd ./bin         # 상대 경로 (cd bin 과 동일)
cd               # 홈 디렉터리로
cd -             # 직전 디렉터리로
cd ~root         # 특정 사용자(root)의 홈으로
```
- pwd : print working directory
- cd : change directory

### ls
```bash
ls               # 현재 디렉터리 목록
ls /etc /usr     # 여러 디렉터리 지정
ls -l            # 긴 형식
ls -a            # 숨김 파일 포함 전체 (--all)
ls -A            # -a에서 . 과 .. 제외 (--almost-all)
ls -d /etc       # 내용이 아니라 디렉터리 자체만
ls -F            # 이름 뒤에 표시 문자 (디렉터리 /, 실행 파일 *)

# l과 함께 쓰면 결과가 보이는 옵션
ls -ld /etc      # 디렉터리 자체의 상세 정보
ls -lh           # 파일 크기를 읽기 쉽게 (--human-readable)
ls -lr           # 역순
ls -lS           # 크기순 (큰 것부터)
ls -lt           # 수정 시간순 (최신부터)
```
- ls : list

### ls -l 출력 결과 해석
```
-rw-r--r--  1  user  group  1024  Jan 1 10:00  file.txt
```
| 필드 | 의미 |
|---|---|
| `-rw-r--r--` | 첫 글자 = 파일 타입(`-` 일반 파일, `d` 디렉터리, `l` 심볼릭 링크), 이어서 소유자·그룹·그 외 사용자 권한(3글자씩) |
| `1` | 하드 링크 수 |
| `user` `group` | 소유자, 소유 그룹 |
| `1024` | 크기(바이트) |
| `Jan 1 10:00` | 마지막 수정 일시 |
| `file.txt` | 파일명 |

### file
```bash
file /etc/passwd     # 파일 종류 확인 (ASCII, UTF-8 등)
file /bin/ls
less /etc/passwd     # 한 화면씩 보기
```
- file : 파일 타입 체크 (`file 파일명`)

- `less`: 위아래 스크롤 가능 (`more`는 앞으로만)
- `less` 조작: `Space` 다음 페이지 / `b` 이전 페이지 / `/단어` 검색 / `q` 종료

## 파일 이름 규칙
- `.` 으로 시작하는 파일은 **숨김 파일**
- 대소문자 구분
- 확장자는 **필수 개념이 아님**: 파일 용도는 확장자가 아니라 내용으로 판단 (`file` 명령어)
- 공백은 가능하지만 **쓰지 않는 것이 원칙** (`my_file.txt` 처럼 `_` 사용)

## 리눅스의 주요 시스템 디렉터리
| 경로 | 용도 |
|---|---|
| `/` | 루트, 파일 시스템의 시작 |
| `/etc` | 설정 파일 |
| `/home` | 일반 사용자 홈 |
| `/root` | 관리자(root) 홈 |
| `/bin`, `/sbin` | 기본 / 관리자용 실행 파일 |
| `/boot` | 부팅 파일 |
| `/var` | 변하는 데이터 (로그 `/var/log`, DB 등) |
| `/tmp` | 임시 파일 |
| `/usr` | 설치된 프로그램과 지원 파일 |
| `/mnt` | 장치 마운트 |
| `/dev` | 장치 파일 |

중요 `/etc` 파일
- `/etc/passwd`: **사용자 계정 목록**

```bash
ls / # 루트 디렉터리 하위에 무엇이 있는지 확인
less /etc/passwd # 사용자 계정 목록 확인
```

## 와일드카드 (globbing)
- 셸이 파일 이름 묶음을 지정하게 해주는 특수 문자

| 패턴 | 의미 |
|---|---|
| `*` | 모든 문자(0개 이상) |
| `?` | 문자 정확히 1개 |
| `[abc]` | a, b, c 중 하나 |
| `[!abc]` | a, b, c가 **아닌** 문자 |
| `[[:class:]]` | 문자 클래스에 속하는 문자 |

| 문자 클래스 | 의미 |
|---|---|
| `[:alnum:]` | 영문자 + 숫자 |
| `[:alpha:]` | 영문자 |
| `[:digit:]` | 숫자 |
| `[:lower:]` | 소문자 |
| `[:upper:]` | 대문자 |

- `[a-z]` 같은 범위 대신 **문자 클래스 권장** (환경(locale)에 따라 범위 순서가 달라질 수 있음)

### 실습 준비
```bash
mkdir -p ~/playground/glob
cd ~/playground/glob
touch a.txt b.txt bb.txt Data123 Data12 BACKUP.001 BACKUP.12 Report.md 1.log note.log
```

### 패턴 연습
```bash
ls *                          # 모든 파일
ls b*.txt                     # b로 시작, .txt로 끝남
ls Data???                    # Data + 정확히 3글자
ls [abc]*                     # a, b, c 중 하나로 시작
ls BACKUP.[0-9][0-9][0-9]     # BACKUP. + 숫자 3개
ls [[:upper:]]*               # 대문자로 시작
ls [![:digit:]]*              # 숫자로 시작하지 않음
ls *[[:lower:]123]            # 소문자 또는 1,2,3으로 끝남
```

## 파일·디렉터리 조작

### mkdir (디렉터리 생성)
`mkdir directory...` (여러 개 동시 생성 가능)

```bash
cd ~/playground
mkdir dir1
mkdir dir2 dir3          # 여러 개
mkdir -p a/b/c           # 중간 경로까지 한 번에 생성
touch file1 file2        # 빈 파일 생성 (실습용)
```

### cp (복사)
`cp item... directory` (여러 개 동시 복사 가능)

| 옵션 | 기능 |
|---|---|
| `-a` | 소유권·권한 등 **모든 속성 보존** 복사 (디렉터리도 복사) |
| `-i` | 덮어쓰기 전 확인 (기본값은 확인 없이 덮어씀) |
| `-r` | 디렉터리를 내용까지 재귀 복사 (**디렉터리 복사 시 필수**) |
| `-u` | 대상에 없거나 더 최신인 파일만 복사 |
| `-v` | 복사 내용 표시 |

```bash
cp file1 file2               # file2 있으면 덮어씀, 없으면 생성
cp -i file1 file2            # file2 있으면 덮어쓸지 질문
cp file1 file2 dir1          # 여러 파일을 dir1에 복사 (dir1 존재해야 함)
cp dir1/* dir2               # dir1 안의 모든 파일을 dir2로 (dir2 존재해야 함)
cp -r dir1 dir2              # dir2 없으면 dir1 내용으로 생성, 있으면 dir2 안에 dir1이 복사됨
cp -v file1 dir3             # 과정 출력
```

### mv (이동·이름 변경)
`mv item... directory` (여러 개 이동 가능)

| 옵션 | 기능 |
|---|---|
| `-i` | 덮어쓰기 전 확인 (기본값은 확인 없이 덮어씀) |
| `-u` | 대상에 없거나 더 최신인 파일만 이동 |
| `-v` | 이동 내용 표시 |

```bash
mv file1 file9               # 이름 변경 (file9 있으면 덮어씀, file1은 사라짐)
mv -i file9 file2            # file2 있으면 질문
touch f1 f2
mv f1 f2 dir1                # 여러 파일을 dir1로 이동 (dir1 존재해야 함)
mv dir3 dir4                 # dir4 없으면 이름 변경, 있으면 dir4 안으로 이동
```

### rm (삭제)
`rm item...`

| 옵션 | 기능 |
|---|---|
| `-i` | 삭제 전 확인 (`y`만 승인, 그 외는 거부) |
| `-r` | 디렉터리와 하위 내용 재귀 삭제 (**디렉터리 삭제 시 필수**) |
| `-f` | 없는 파일 무시, 확인·오류 메시지 없이 강제 삭제 |
| `-v` | 삭제 내용 표시 |

```bash
rm -i file2
rm -v f1
rm -r dir4
rm -rf a                     # 확인 없이 삭제 (주의)
```

- **삭제는 휴지통 없이 바로 사라짐.** `rm -rf`는 특히 조심
- 와일드카드 삭제 전에는 **`ls`로 먼저 대상 확인**을 들인다.

```bash
ls *.log       # 대상 확인
rm *.log       # 확인 후 삭제
```

## 리눅스 파일의 구성
- 데이터 부분 (내용) + 이름 부분 (링크)
- 파일 이름은 링크로 만들어지므로 **파일에는 항상 링크가 1개 이상** 존재
- `ls -l` 2번째 필드 = 하드 링크 수
- `ls -li` 첫 번째 필드 = **inode 번호** (이때 링크 수는 3번째로 밀림) 같으면 같은 파일

![alt text](image-37.png)

  
## 2가지 링크 ( 하드 링크, 심볼릭 링크 )
```bash
ln file link        # 하드 링크
ln -s item link     # 심볼릭 링크
```

### 하드 링크 (Hard Link)
- 같은 파일 시스템 안의 파일만 가능
- 디렉터리는 불가
- 링크 하나를 삭제해도 **다른 링크가 있으면 내용 유지** (링크 수가 0이 되면 실제 데이터 해제)
- 링크 표시가 없어 `ls -l`로는 구분 불가 → inode 번호로 확인

### 심볼릭 링크 (Symbolic Link)
- 원본의 경로를 가리키는 특수 파일 (Windows 바로가기와 유사). **실무에서 많이 사용**
- 파일·디렉터리 모두 가능, 다른 파일 시스템도 가능
- 링크 삭제: 링크만 사라지고 원본은 유지
- 원본 삭제: 링크는 남지만 **깨진 링크**가 됨
- `ls -l`에서 `l` 타입으로 표시, **크기(5번째 필드) = 경로 문자열 길이**
- 대부분의 파일 작업은 링크가 아니라 **대상(원본)에서 수행**됨

### 실습
```bash
cd ~/playground
echo hello > origin.txt
ln origin.txt hard.txt          # 하드 링크
ln -s origin.txt sym.txt        # 심볼릭 링크
ls -li                          # hard.txt는 origin.txt와 inode 동일, sym.txt는 다름
ls -l sym.txt                   # sym.txt -> origin.txt, 크기 10 (문자 수)

rm origin.txt                   # 원본 삭제
cat hard.txt                    # hello (내용 유지)
cat sym.txt                     # 오류 (깨진 링크)
```

### 하드 링크 vs 심볼릭 링크: 경로 관점
| 구분 | 하드 링크 `ln 원본 링크` | 심볼릭 링크 `ln -s 대상 링크` |
|---|---|---|
| 원본 경로 해석 | 명령 실행 **순간 현재 위치(`pwd`) 기준**으로 찾음 | **적은 문자열 그대로 저장**하고, 접근할 때마다 **링크가 있는 디렉터리 기준**으로 해석 |
| 저장되는 것 | 경로 없음 (같은 inode에 이름만 추가) | 경로 문자열 |
| 원본 이름 변경·이동 | 영향 없음 (내용 유지) | 깨진 링크 |

- 링크 이름(마지막 인자)의 위치는 **둘 다 현재 위치(`pwd`) 기준**
- 헷갈리는 부분은 **첫 번째 인자(원본/대상)** 뿐

```bash
cd ~/playground
echo hi > file.txt
mkdir dir6

ln file.txt dir6/hard           # 원본: pwd 기준으로 file.txt를 지금 찾음
ln -s ../file.txt dir6/sym      # "../file.txt" 문자열이 저장됨 (dir6 기준으로 해석)
ls -li file.txt dir6            # hard는 file.txt와 inode 동일, sym은 -> ../file.txt

mv file.txt moved.txt           # 원본 이름 변경
cat dir6/hard                   # hi (이름과 무관하게 같은 파일)
cat dir6/sym                    # 오류 (../file.txt가 더 이상 없음)
```