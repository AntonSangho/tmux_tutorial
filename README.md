# tmux 설정 및 사용법

나만의 tmux 설정 파일과 사용법을 정리한 저장소입니다.

## 설치

```bash
cp .tmux.conf ~/.tmux.conf
```

기존 tmux 세션에서 설정을 리로드합니다:

```bash
tmux source-file ~/.tmux.conf
```

### 셸 단축 명령어 설치 (선택)

`~/.bashrc`에 아래 alias를 추가하면 `tm` / `ta` 명령어를 사용할 수 있습니다:

```bash
alias tm='tmux new-session -s'    # tm <name> : 새 세션 생성
alias ta='tmux attach-session -t' # ta <name> : 세션에 연결
```

적용:

```bash
source ~/.bashrc
```

#### 사용 예시

```bash
tm work   # "work" 세션 생성
ta work   # "work" 세션에 연결
```

## 주요 설정

| 설정 | 내용 |
|------|------|
| 마우스 | 활성화 |
| 자동 화면 분할 | 새 세션 시작 시 좌/우 수직 분할 |
| 창 번호 | 1부터 시작 |
| 히스토리 | 10000줄 |
| 색상 | 256색 지원 |

## 키 바인딩

prefix는 기본값 `Ctrl+b`입니다.

### pane 이동 (prefix + h/j/k/l)

| 키 | 동작 |
|----|------|
| `prefix` + `h` | 왼쪽 pane으로 이동 |
| `prefix` + `j` | 아래 pane으로 이동 |
| `prefix` + `k` | 위 pane으로 이동 |
| `prefix` + `l` | 오른쪽 pane으로 이동 |

### pane 크기 조절 (prefix + H/J/K/L)

| 키 | 동작 |
|----|------|
| `prefix` + `H` | 왼쪽으로 5칸 확장 |
| `prefix` + `J` | 아래로 5칸 확장 |
| `prefix` + `K` | 위로 5칸 확장 |
| `prefix` + `L` | 오른쪽으로 5칸 확장 |

### 창/pane 관리

| 키 | 동작 |
|----|------|
| `prefix` + `c` | 현재 경로에서 새 창 열기 |
| `prefix` + `%` | 현재 경로에서 수직 분할 |
| `prefix` + `"` | 현재 경로에서 수평 분할 |
| `prefix` + `r` | 설정 파일 리로드 |

## 복사하기 (vi 모드)

`xclip`이 필요합니다:

```bash
sudo apt install xclip
```

### 복사 순서

1. **복사 모드 진입**: `prefix` + `[`
2. **커서 이동**: `h/j/k/l` (vim 키)
3. **선택 시작**: `v`
4. **복사**: `y` (tmux 버퍼에 저장)
5. **붙여넣기**: `prefix` + `]`

### 시스템 클립보드 연동

| 키 | 동작 |
|----|------|
| `prefix` + `Ctrl+c` | tmux 버퍼 -> 시스템 클립보드 |
| `prefix` + `Ctrl+v` | 시스템 클립보드 -> tmux에 붙여넣기 |
