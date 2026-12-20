# TUTO
### 리눅스 입문자를 위한 GameShell 한국어화 및 학습 지원 기능 개선

## 1. 프로젝트 소개

TUTO는 리눅스 입문자가 실제 터미널 환경에서 명령어를 직접 실행하고 익힐 수 있도록 오픈소스 프로젝트 GameShell을 한국어화하고 학습 지원 기능을 개선한 프로젝트입니다.

기존 GameShell의 미션 진행 및 실습 결과 검증 구조를 기반으로 한국어 UI와 미션 번역을 적용하고, 단계별 힌트, 학습 통계, 챕터 탐색, 필수 패키지 점검, AI 펫 등의 기능을 추가했습니다.

별도의 웹사이트나 외부 학습 서버 없이 실제 Linux 터미널에서 학습할 수 있으며, AI 펫은 로컬 LLM을 활용하여 학습 중 발생하는 문제를 해결하도록 돕습니다.

## 2. 주요 기능

### 한국어 지원
- GameShell UI 한국어화
- 전체 46개 미션 목표 번역
- 45개 미션 힌트 번역
- UTF-8 환경에서 한국어 출력 지원

### 미션 학습
- `ls`, `cd`, `mkdir`, `touch` 등 기본 Linux 명령어 실습
- 파일 생성, 복사, 이동, 확인 및 삭제 과정 학습
- `nano`, `vim`, `vi` 텍스트 편집기 실습
- 실제 Bash/Zsh 셸에서 명령어를 실행하고 결과 확인

### 단계별 힌트 - `gsh hint`
- 미션별 단계적 힌트 제공
- 원하는 단계의 힌트 확인
- `gsh hint all`로 전체 힌트 확인

### AI 펫 - `gsh pet`
- 로컬 LLM 기반 대화형 학습 도우미
- 현재 미션, 작업 경로, 최근 명령어, 실패 횟수 등을 바탕으로 답변 생성
- 질문과 상호작용에 따른 펫 성장 및 유대감 시스템
- AI 모델을 사용할 수 없는 경우 공식 힌트로 대체

### 학습 통계 - `gsh stat`
- 전체 미션 진행률 확인
- 완료, 건너뜀, 잔여 미션 표시
- 플레이 시간 및 세션 정보 제공

### 챕터 탐색 - `gsh chapter`
- 챕터별 미션 구성 및 진행 상태 확인
- 챕터별 완료 현황 표시
- 원하는 챕터의 첫 번째 미션으로 이동

### 필수 패키지 점검 - `gsh deps`
- 미션 수행에 필요한 명령어 설치 여부 확인
- 누락된 패키지 및 설치 방법 안내
- 필요한 환경을 준비한 후 미션으로 복귀

## 3. 기술 스택

| 기술 | 활용 내용 |
|---|---|
| Linux / Ubuntu | 실행 및 테스트 환경 |
| Bash / Zsh | 터미널 명령 실행 및 GameShell 기반 구조 |
| Shell Script | 미션, 힌트, 패키지 점검 기능 구현 |
| GNU gettext | UI 한국어 번역 |
| AWK | 미션 진행 기록 분석 및 통계·챕터 정보 처리 |
| Python | AI 펫 인터페이스 및 Ollama 연동 |
| Ollama | 로컬 LLM 실행 |
| Qwen2.5 1.5B | AI 펫 대화 모델 |
| apt-get | Ubuntu 패키지 설치 안내 |

## 4. 설치 및 실행

### 4-1. 저장소 복제

```bash
git clone https://github.com/VC921/2026_OSB_Project_Group_6.git
cd 2026_OSB_Project_Group_6
```

### 4-2. 실행 권한 부여

```bash
chmod +x start.sh
```

### 4-3. 프로그램 실행

```bash
./start.sh -L ko
```

한국어 메시지가 적용되지 않는 환경에서는 다음 명령어로 실행할 수 있습니다.

```bash
LC_MESSAGES=ko_KR.utf8 ./start.sh -L ko
```

한국어 메시지를 사용하려면 시스템에 `ko_KR.utf8` 로케일이 설치되어 있어야 합니다.

### 4-4. AI 펫 설정

AI 펫은 Ollama와 Qwen2.5 1.5B 모델을 사용합니다.

Ollama 및 모델이 준비되어 있지 않은 경우 AI 펫 설정 과정에서 설치 안내를 받을 수 있습니다.

- 실행 도구: Ollama
- 기본 모델: `qwen2.5:1.5b`

## 5. 주요 명령어

| 명령어 | 기능 |
|---|---|
| `gsh goal` | 현재 미션의 목표 확인 |
| `gsh check` | 미션 수행 결과 검사 |
| `gsh hint` | 단계별 힌트 확인 |
| `gsh hint all` | 전체 힌트 확인 |
| `gsh pet` | AI 펫 실행 |
| `gsh stat` | 전체 학습 통계 확인 |
| `gsh chapter` | 챕터 목록 및 진행 현황 확인 |
| `gsh deps` | 미션 필수 패키지 점검 |

## 6. 프로젝트 구조 및 구현

TUTO는 기존 GameShell의 `gsh` 명령 체계와 미션 구조를 유지하면서 학습 지원 기능을 추가하는 방식으로 개발되었습니다.

- **미션 시스템:** 기존 GameShell의 미션 실행 및 검사 스크립트 활용
- **한국어 번역:** GNU gettext와 미션별 `goal/ko.txt`, `hint/ko.txt` 파일 활용
- **힌트 시스템:** `scripts/_gsh_hint`를 통한 단계별 힌트 제공
- **챕터 시스템:** 언어별 챕터 정의와 미션 진행 기록을 AWK로 분석
- **통계 시스템:** 미션 진행 로그를 기반으로 학습 통계 계산
- **AI 펫:** Python과 Ollama를 연동하여 현재 학습 상황에 맞는 답변 생성
- **패키지 점검:** 미션별 필수 명령어를 확인하고 설치 방법 안내

## 7. 개발 환경

- OS: Ubuntu / Linux
- Shell: Bash / Zsh
- 실행 환경: Linux 터미널
- AI 실행 환경: Ollama
- AI 모델: Qwen2.5 1.5B

## 8. 향후 개선 계획

- Git, tmux 등 중급 Linux 개발 도구 미션 확장
- Docker 기반 실행 환경 개선
- 다양한 Linux 환경에서의 호환성 및 테스트 강화
- 실제 입문자 대상 사용성 평가
- 단계별 힌트와 AI 펫 피드백 품질 개선

## 9. 팀원 및 역할

| 팀원 | 주요 기여 |
|---|---|
| 성민수 | GameShell UI 및 46개 미션 목표·45개 힌트 한국어 번역, `gsh stat` 학습 통계 개선, 기본 미션 디렉터리 정리 및 심볼릭 링크 수정 |
| 윤민성 | 기본 셸 명령어 미션 리워크, 단계별 힌트 기능(`gsh hint`) 구현, 로컬 LLM 기반 AI 펫(`gsh pet`) 및 성장·유대감 시스템 구현 |
| 정래현 | Ollama 설치 과정 오류 수정, 챕터 탐색 기능(`gsh chapter`) 구현, Vim/Vi 편집기 지원, 필수 패키지 점검 기능(`gsh deps`) 구현 |


## 10. 기반 오픈소스 및 라이선스

본 프로젝트는 오픈소스 터미널 학습 게임 GameShell을 기반으로 개발되었습니다.

- Original Project: https://github.com/phyver/GameShell
- Original License: GPL-3.0
- Ollama: https://github.com/ollama/ollama
- Qwen2.5: https://ollama.com/library/qwen2.5

기반 프로젝트 및 활용 오픈소스의 라이선스 조건을 준수합니다.# TUTO 리눅스 튜토리얼


아래는 Gameshell의 기존 README

GameShell: a "game" to teach the Unix shell
===========================================

![Illustration inspired by the game](Images/illustration-small.png)

Teaching first-year university students or high schoolers to use a Unix shell
is not always the easiest or most entertaining of tasks. GameShell was devised
as a tool to help students at the
[Université Savoie Mont Blanc](https://univ-smb.fr) to engage with a *real*
shell, in a way that encourages learning while also having fun. 

The original idea, due to Rodolphe Lepigre, was to run a standard bash session
with an appropriate configuration file that defined "missions" which would be
"checked" in order to progress through the game.

Here is the result...

![GameShell's first mission](Images/gameshell_first_mission_small.gif)


GameShell is available in English, French and Italian.


Feel free to send us your remarks, questions or suggestions by opening
[issues](https://github.com/phyver/GameShell/issues) or submitting
[pull requests](https://github.com/phyver/GameShell/pulls).
We are particularly interested in any new missions you might create!


Getting started
---------------

GameShell should work on any standard Linux system, and also on macOS and BSD
(but we have run fewer tests on the latter systems). On Debian or Ubuntu, the
only dependencies (besides `bash`) are the `gettext-base` and `awk` packages
(the latter is generally installed by default). Some missions have additional
dependencies: these missions will be skipped if the dependencies are not met.
On Debian or Ubuntu, run the following command to install all game and mission
dependencies.
```sh
$ sudo apt install gettext man-db procps psmisc nano tree ncal x11-apps wget
```
Check the [user manual](doc/user_manual.md) to see how to install the game
dependencies on other systems (macOS, BSD, ...).

Assuming all the dependencies are installed, you can try the latest version of
the game by running the following two commands in a terminal.
```sh
$ wget https://github.com/phyver/GameShell/releases/download/latest/gameshell.sh
$ bash gameshell.sh
```
The first command will download the latest version of the game in the form of
a self-extracting archive, and the second command will initialise and run the
game from the downloaded archive. Instructions on how to play are provided in
the game directly.

Note that when you quit the game (with `control-d` or the command `gsh exit`)
your progression will be saved in a new archive (called `gameshell-save.sh`).
Run this archive to resume the game where you left it.


If you prefer not running foreign shell scripts on your computer, you can
generate a Docker image with the following:
```sh
$ mkdir GameShell; cd GameShell
$ wget --quiet https://github.com/phyver/GameShell/releases/download/latest/Dockerfile
$ docker build -t gsh .
$ docker run -it gsh
```
The game will NOT be saved when you exit, and additional flags are required if
you want to run X programs from inside GameShell. Refer to [this
section](./doc/deps.md#running-GameShell-from-a-docker-container) of the user
manual.

Github Codespaces (or VSCode)
-----------------------------

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/phyver/GameShell)

This repository is configured to work with the Visual Studio Code
[Dev Container](https://containers.dev/) extension, which enables GameShell to
be run from a [Github Codespace](https://github.com/features/codespaces).

Once the Codespace is launched (via the above badge), you can run GameShell in
the terminal with the following command.
```sh
bash start.sh
```
An alternative language can be selected using the `-L` option. For example,
the following command will start the game in Italian.
```sh
bash start.sh -L it
```

To get the same experience on your local machine without the limitations/cost
of Codespaces see the [Dev Container docs](https://containers.dev/supporting#tools).

Documentation
-------------

To find out more about GameShell, refer to the following documents:
- The [user manual](doc/user_manual.md) provides information on how to run the
  game on all supported platforms (Linux, macOS, BSD), explains how to run the
  game from the sources, tells you how to generate custom game archives (which
  is useful if you want to use GameShell for teaching a class), and more.
- The [developer manual](doc/dev_manual.md) provides information on how to
  create new missions, how to translate missions, and how to participate
  in the development of the game.


Who is developing GameShell?
----------------------------

### Developers

The game is currently being developed by:
* [Pierre Hyvernat](http://www.lama.univ-smb.fr/~hyvernat) (main developer,
  [pierre.hyvernat@univ-smb.fr](mailto:pierre.hyvernat@univ-smb.fr)),
* [Rodolphe Lepigre](https://lepigre.fr).

### Mission contributors

* Pierre Hyvernat
* Rodolphe Lepigre
* Christophe Raffalli
* Xavier Provencal
* Clovis Eberhart
* Sébastien Tavenas
* Tiemen Duvillard

### Translation

#### Italian Version

* Daniele Scasciafratte (@mte90)
* Paolo Mauri (@maupao)
* Marco Ciampa (@ciampix)
* Antonio Vivace (@avivace)
* Lorenzo Millucci (@lmillucci)
* Sirio Negri (@ziriuz84)
* Domenico Mammola (@domenicomammola)
* Leonardo Canello (@anulo2)
* @michirod
* @serhack
* WhiteShield (@wshield05)
* @gioisco

### Special thanks

* All the students who found *many* bugs in the early versions.
* Joan Stark (a.k.a, jgs), who designed hundreds of ASCII-art pieces in the
  late 90s. Most of the ASCII-art encountered in GameShell are due to her.


Licence
-------

GameShell is released under the [GPLv3](https://www.gnu.org/licenses/gpl-3.0.en.html).

Please link to this repository if you use GameShell.

GameShell is open source and free to use. One way you can acknowledge the work
it required is by sending an actual postcard to

```
  Pierre Hyvernat
  Laboratoire de Mathématiques, CNRS UMR 5127
  Université de Savoie
  73376 Le Bourget du Lac
  FRANCE
```

