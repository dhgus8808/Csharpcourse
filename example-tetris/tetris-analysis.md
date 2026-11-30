<!--
  게임 분석 템플릿의 채운 예시: 테트리스
  - 그림 1(게임 화면)은 자리만 있습니다. 직접 플레이한 화면을 캡처해 images/game-screen.png로 바꿔 넣으세요.
  - 그림 2~8은 이 문서를 위해 직접 그린 그림입니다.
  - C# 코드는 .NET 10 콘솔 프로젝트에서 컴파일하고 실행해 확인했습니다.
-->

# 게임 분석: 테트리스 (Tetris)

| 항목 | 내용 |
| --- | --- |
| 게임 제목 | 테트리스 (Tetris) |
| 출시 연도 · 개발 | 1984년 · 알렉세이 파지노프 (소련 과학 아카데미 컴퓨터 센터) |
| 장르 | 낙하 블록 퍼즐 |
| 분석한 판 (버전 · 플랫폼) | 테트리스 가이드라인 규칙을 따르는 최근 판 (10 × 20 보드, 7-bag, 다음 블록 미리보기) |
| 분석한 사람 | (예시) |
| 분석 날짜 | 2026-11-29 |

> **한 줄 요약:** 떨어지는 블록을 옮기고 돌려 빈틈없이 쌓고, 가로줄을 채워 지우며 최대한 오래 버틴다.

---

## 1. 실제 게임 분석

### 1-1. 게임 화면

![게임 화면](images/game-screen.png)

*그림 1. 블록이 떨어지는 중인 플레이 화면 (보드 · 다음 블록 · 점수가 함께 보이는 장면) · 출처: (직접 캡처한 화면을 넣는다)*

### 1-2. 화면에서 찾은 요소

| 화면 요소 | 하는 일 | 바뀌는 값 (상태) | 맡을 클래스 |
| --- | --- | --- | --- |
| 보드 (10 × 20 격자) | 쌓인 블록을 보여 주고, 가로줄이 차면 지운다 | 칸마다 빈 칸인지, 어떤 블록인지 | `Board` |
| 떨어지는 블록 | 플레이어가 옮기고 돌린다 | 위치 (x, y), 지금 모양 (회전) | `Tetromino` (`TShape` 등 7종) |
| 다음 블록 미리보기 | 앞으로 나올 블록의 순서를 보여 준다 | 다음 블록들의 순서 | `PieceBag` |
| 점수 · 지운 줄 · 레벨 | 결과를 숫자로 보여 준다 | 점수, 지운 줄 수, 레벨 | `TetrisGame` |
| 방향키 · 회전 키 (화면 밖) | 블록을 움직이는 입력 | 이번 틱에 누른 키 | `IInputSource`, `KeyboardInput` |
| 홀드 칸 | 블록 하나를 맡겨 두었다가 바꿔 쓴다 | 맡겨 둔 블록 | 이번 분석에서는 제외 |

### 1-3. 관찰한 규칙

- 블록은 7종 (I, O, T, S, Z, J, L)이고 모두 4칸짜리다.
- 블록은 일정 시간마다 한 칸씩 저절로 내려오고, 레벨이 오를수록 빨리 내려온다.
- 벽이나 쌓인 블록에 막히면 그쪽으로 옮기거나 돌릴 수 없다.
- 더 내려갈 수 없으면 그 자리에 고정되고, 다음 블록이 위에서 나온다.
- 가로줄 10칸이 모두 차면 그 줄이 사라지고 위의 줄들이 내려온다. 한 번에 여러 줄을 지울수록 점수가 크다 (4줄 = 테트리스).
- 블록을 7개씩 끊어 보면 7종이 한 번씩 섞여 나온다 (7-bag).
- 새 블록이 나올 자리가 이미 막혀 있으면 게임이 끝난다.

---

## 2. 클래스 설계

### 2-1. 클래스 다이어그램

![테트리스 클래스 다이어그램](images/class-diagram.png)

*그림 2. 테트리스 클래스 다이어그램 · UML 표기 (선의 뜻은 그림 왼쪽 아래 표기법)*

### 2-2. 클래스 설명

| 클래스 | 종류 | 가진 것 (필드) | 하는 것 (메서드) | 이렇게 나눈 이유 |
| --- | --- | --- | --- | --- |
| `TetrisGame` | 클래스 | `board`, `current`, `bag`, `input`, `commands`, `score`, `isOver` | `Step()` 루프 한 번, `Apply(cmd)` 명령 하나 처리, `TryMove(dx, dy)` | 입력 → 갱신의 순서를 한곳에서 지킨다 |
| `Board` | 클래스 | `cells : int[20, 10]`, `rowCount : int[20]` | `CanPlace(p)` 충돌 검사, `Lock(p)` 고정, `ClearLines()` 줄 지우기 | 쌓인 칸을 아는 것은 보드뿐이다 |
| `Tetromino` | 추상 클래스 | `Kind` (1~7), `X`, `Y`, `shape : int[,]` | `Move`, `RotateCW`, `RotateCCW`, `GetCells` | 7종이 같은 이동 · 회전 코드를 쓴다 |
| `IShape` `OShape` `TShape` `SShape` `ZShape` `JShape` `LShape` | 클래스 (`Tetromino` 상속) | 없음 (부모에게 넘긴다) | 생성자에서 종류 번호와 모양 배열만 넘긴다 | 종류마다 다른 것은 모양뿐이다 |
| `PieceBag` | 클래스 | `next : Queue<Tetromino>`, `rng : Random` | `Next()`, `Preview(n)`, `Refill()` | 다음 블록 순서 규칙 (7-bag)을 게임 루프에서 떼어 낸다 |
| `IInputSource` | 인터페이스 | 없음 (약속만) | `TryRead(out Command)` 입력 하나 돌려주기 | 키보드 · AI · 녹화 재생이 같은 약속을 쓴다 |
| `KeyboardInput` | 클래스 (`IInputSource` 구현) | `keyMap : Dictionary<ConsoleKey, Command>` | `TryRead(out Command)` | 입력 장치를 바꿔도 `TetrisGame`은 그대로다 |
| `Command` | 열거형 | `Left`, `Right`, `RotateCW`, `SoftDrop`, `HardDrop` | — | 키 대신 "무엇을 할지"로 입력을 주고받는다 |

### 2-3. 관계 설명

| 관계 | 종류 | 설명 |
| --- | --- | --- |
| `TetrisGame` → `Board` | 포함 | 게임이 보드를 만들고 끝까지 가진다. 한 판에 보드 하나. |
| `TetrisGame` → `PieceBag` | 포함 | 다음 블록 봉지도 한 판에 하나. |
| `TetrisGame` → `Tetromino` | 연관 | 지금 떨어지는 블록 하나를 `current`로 가리킨다. 고정되면 다음 블록으로 바뀐다. |
| `TetrisGame` → `IInputSource` | 연관 | `KeyboardInput`이 아니라 인터페이스를 가리킨다. |
| `Board` → `Tetromino` | 사용 | `CanPlace` · `Lock`에서 블록의 4칸 좌표를 읽기만 한다. |
| `PieceBag` → `Tetromino` | 생성 | `Refill`에서 7종을 만들어 큐에 담는다. |
| `TShape` 등 → `Tetromino` | 상속 | 이동 · 회전 · 칸 계산은 부모 것을 그대로 쓴다. |
| `KeyboardInput` → `IInputSource` | 구현 | `TryRead` 약속을 키보드로 지킨다. |
| `IInputSource` → `Command` | 사용 | 입력 하나를 `Command` 값으로 돌려준다. |

### 2-4. 설계 판단

- **추상 클래스로 만든 것과 이유:** `Tetromino`. 7종이 이동 · 회전 · 칸 계산 코드를 똑같이 쓰고 (공통 구현), 모양만 다르다. `new Tetromino()`처럼 모양 없는 블록은 만들 수 없게 막는다.
- **인터페이스로 만든 것과 이유:** `IInputSource`. 공통 구현은 없고 "입력 하나를 돌려준다"는 약속만 있다. 키보드 대신 AI나 녹화 재생을 꽂아도 `TetrisGame`은 고치지 않는다.
- **고민했지만 따로 만들지 않은 클래스와 이유:**
  - `Cell` — 칸 하나는 숫자 하나 (0~7)면 충분해서 `int`로 두었다. 칸 200개를 객체로 만들면 코드만 늘어난다.
  - `ScoreRule` — 점수 규칙이 하나뿐이라 `TetrisGame` 안에 두었다. 규칙을 바꿔 끼울 일이 생기면 그때 나눈다.
  - `Board`는 블록을 필드로 가지지 않는다. 블록은 고정되는 순간 보드 칸의 숫자가 된다.

---

## 3. 자료구조와 알고리즘

### 3-1. 자료구조

#### ① 2차원 배열 `int[20, 10]` + 줄별 칸 수 `int[20]` — 보드

![보드 2차원 배열](images/ds-board-array.png)

*그림 3. 보드 칸 배열과 줄마다 채운 칸 수*

- **담는 것:** 칸마다 0 (빈 칸) 또는 1~7 (블록 종류). `rowCount`에는 줄마다 채운 칸 수.
- **쓰는 클래스:** `Board` (`cells`, `rowCount`)
- **고른 이유:** 보드 크기가 10 × 20으로 정해져 있어 늘어나거나 줄 일이 없다. `cells[행, 열]`로 바로 찾아가고, 화면 격자와 모양이 같아 그리기도 쉽다. `List<List<int>>`보다 단순하다. `rowCount`를 따로 두면 "이 줄이 꽉 찼나"를 10칸을 세지 않고 비교 한 번으로 안다.
- **주요 연산과 시간 복잡도:** 칸 읽기 · 쓰기 O(1) · 줄이 꽉 찼는지 확인 O(1) · 블록 고정 O(4)

```csharp
public class Board
{
    public const int Width = 10, Height = 20;
    private readonly int[,] cells = new int[Height, Width];  // 0 = 빈 칸, 1~7 = 블록 종류
    private readonly int[] rowCount = new int[Height];       // 줄마다 채운 칸 수

    public void Lock(Tetromino piece)
    {
        foreach (var (row, col) in piece.GetCells())
        {
            cells[row, col] = piece.Kind;   // 블록이 보드 칸의 숫자가 된다
            rowCount[row]++;                // 그 줄의 칸 수도 함께 센다
        }
    }
}
```

#### ② `Queue` — 입력 명령과 다음 블록

![Queue 두 개](images/ds-queues.png)

*그림 4. 입력 명령 큐와 다음 블록 큐*

- **담는 것:** `commands`에는 이번 틱에 누른 입력 (`Command`), `next`에는 앞으로 나올 블록 (`Tetromino`)
- **쓰는 클래스:** `TetrisGame.commands`, `PieceBag.next`
- **고른 이유:** 둘 다 들어온 순서대로 처리해야 한다 (FIFO). ← ← 회전 순으로 눌렀으면 그 순서대로 움직여야 하고, 블록도 미리보기에 보인 순서대로 나와야 한다. 앞에서 꺼내고 뒤에 넣기만 하므로 `List`보다 `Queue`가 의도를 잘 드러낸다.
- **주요 연산과 시간 복잡도:** `Enqueue` · `Dequeue` O(1) · 앞에서 n개 엿보기 O(n)

```csharp
// TetrisGame.Step() 안
// ① 입력: 이번 틱에 들어온 입력을 모두 뒤에 넣는다
while (input.TryRead(out Command cmd))
    commands.Enqueue(cmd);

// ② 갱신: 먼저 들어온 것부터 꺼내 처리한다
while (commands.Count > 0)
    Apply(commands.Dequeue());
```

### 3-2. 알고리즘

#### ① 충돌 검사 — 블록이 그 자리에 있을 수 있나

![충돌 검사](images/algo-collision.png)

*그림 5. 옮겨 보고 4칸을 검사하는 세 가지 경우*

- **문제:** 옮기거나 돌리거나 내리기 전에, 블록이 벽 밖으로 나가거나 쌓인 블록과 겹치지 않는지 알아야 한다.
- **단계:**
  1. 블록을 먼저 새 자리로 옮겨 본다 (`Move`).
  2. 블록의 4칸마다 ① 좌우 벽 안인가 ② 바닥 위인가 ③ 빈 칸인가를 묻는다.
  3. 하나라도 아니면 원래 자리로 되돌린다. 아래로 내려가다 막혔으면 그 자리에 고정 (`Lock`)한다.
- **쓰는 곳 (클래스 · 메서드):** `Board.CanPlace`, `TetrisGame.TryMove`
- **시간 복잡도:** O(4). 블록이 늘 4칸이라 보드 크기와 상관없다.

```csharp
// Board
public bool CanPlace(Tetromino piece)
{
    foreach (var (row, col) in piece.GetCells())   // 블록의 4칸
    {
        if (col < 0 || col >= Width || row < 0 || row >= Height) return false;  // 벽·바닥 밖
        if (cells[row, col] != 0) return false;                                  // 이미 찬 칸
    }
    return true;
}

// TetrisGame
private bool TryMove(int dx, int dy)
{
    current.Move(dx, dy);                 // 먼저 옮겨 보고
    if (board.CanPlace(current)) return true;
    current.Move(-dx, -dy);               // 안 되면 되돌린다
    return false;
}
```

#### ② 회전 — 모양 배열을 시계 방향으로 90°

![배열 회전](images/algo-rotation.png)

*그림 6. T 블록 3 × 3 배열의 시계 방향 회전*

- **문제:** 회전 키를 누르면 모양이 시계 방향으로 90° 돌아야 한다. 7종마다 네 방향 모양을 다 적어 두는 대신 계산으로 만든다.
- **단계:**
  1. 같은 크기의 n × n 새 배열을 만든다 (T · S · Z · J · L은 3 × 3, I는 4 × 4, O는 2 × 2).
  2. `result[r, c] = shape[n − 1 − c, r]`로 칸을 옮긴다. 원래 맨 윗줄이 맨 오른쪽 열이 된다.
  3. 돌린 뒤 `CanPlace`가 false면 반대로 돌려 (`RotateCCW`) 되돌린다.
- **쓰는 곳 (클래스 · 메서드):** `Tetromino.RotateCW` / `RotateCCW`, `TetrisGame.Apply`
- **시간 복잡도:** O(n²). n이 2~4라서 사실상 상수.
- **실제 게임과 다른 점:** 가이드라인 테트리스의 회전 규칙 (SRS)도 모양 상자째 돌리는 방식은 같다. 다만 막혔을 때 바로 포기하지 않고, 정해진 옆 칸 몇 곳으로 밀어 보는 벽 차기 (wall kick)를 더 한다. 이 예시는 벽 차기를 뺐다.

```csharp
// Tetromino: 시계 방향 90°, 원래 맨 윗줄이 맨 오른쪽 열이 된다
public static int[,] RotateMatrixCW(int[,] shape)
{
    int n = shape.GetLength(0);            // 3×3 또는 4×4
    var result = new int[n, n];
    for (int r = 0; r < n; r++)
        for (int c = 0; c < n; c++)
            result[r, c] = shape[n - 1 - c, r];
    return result;
}

// TetrisGame.Apply 안
case Command.RotateCW:
    current.RotateCW();
    if (!board.CanPlace(current)) current.RotateCCW();   // 막히면 되돌린다
    break;
```

#### ③ 줄 지우기 — read · write 두 위치로 한 번 훑기

![줄 지우기](images/algo-line-clear.png)

*그림 7. 떨어진 두 줄 (17, 19)을 한 번에 지우는 과정*

- **문제:** 블록이 고정된 뒤 꽉 찬 줄을 지우고 위의 줄들을 내려야 한다. 꽉 찬 줄이 서로 떨어져 있을 수도 있다.
- **단계:**
  1. `read`와 `write`를 맨 아래 줄 (19)에 둔다.
  2. `read`를 위로 올리며, 꽉 찬 줄 (`rowCount == 10`)은 건너뛰고, 아니면 `write` 줄에 복사한 뒤 `write`를 한 칸 올린다.
  3. 다 훑은 뒤 `write`보다 위의 줄은 모두 비운다. 지운 줄 수 = `write + 1`.
- **쓰는 곳 (클래스 · 메서드):** `Board.ClearLines` → 돌려준 줄 수로 `TetrisGame`이 점수를 더한다.
- **시간 복잡도:** O(가로 × 세로) = 200칸을 한 번. 줄 하나를 지울 때마다 위를 통째로 내리면 같은 줄을 여러 번 옮긴다.

```csharp
// Board
public int ClearLines()
{
    int write = Height - 1;                         // 남길 줄을 놓을 자리
    for (int read = Height - 1; read >= 0; read--)  // 아래 줄부터 위로
    {
        if (rowCount[read] == Width) continue;      // 꽉 찬 줄은 건너뛴다 = 지운다
        CopyRow(read, write);                       // 칸과 rowCount를 함께 옮긴다
        write--;
    }
    int cleared = write + 1;                        // 건너뛴 줄 수
    for (int row = write; row >= 0; row--)
        ClearRow(row);                              // 위쪽 남은 줄은 빈 줄로
    return cleared;
}
```

#### ④ 7-bag 무작위 — 7종을 섞어 한 봉지씩

![7-bag](images/algo-7bag.png)

*그림 8. Fisher–Yates 섞기 과정과 두 봉지를 이어 꺼낸 순서*

- **문제:** 매번 7종 중 하나를 그냥 뽑으면 같은 블록이 몰리거나, I 블록이 한참 안 나올 수 있다.
- **단계:**
  1. 7종을 한 번씩 배열에 넣는다.
  2. Fisher–Yates로 섞는다. `i`를 6부터 1까지 내리며 0 ~ `i` 중 하나 (`j`)와 자리를 바꾼다. 바꾼 뒤 `i` 자리는 확정이다.
  3. 섞인 7개를 큐 뒤에 붙인다. 큐가 7개보다 적어지면 한 봉지를 더 붙인다.
- **쓰는 곳 (클래스 · 메서드):** `PieceBag.Refill`, `PieceBag.Next`
- **시간 복잡도:** 한 봉지에 O(7). 7! = 5,040가지 순서가 모두 같은 확률로 나온다.
- **효과:** 같은 종류가 이어서 나오는 것은 최대 2번 (봉지 경계)이고, 같은 블록이 다시 나오기까지 사이에 끼는 블록은 최대 12개다.
- **참고:** .NET 8부터는 `Random.Shared.Shuffle(bag)`으로도 섞을 수 있다. 여기서는 원리를 보이려고 직접 썼다.

```csharp
public class PieceBag
{
    private readonly Queue<Tetromino> next = new();
    private readonly Random rng = new();

    public PieceBag() => Refill();

    public Tetromino Next()
    {
        if (next.Count < 7) Refill();          // 미리보기가 모자라지 않게 한 봉지 더
        return next.Dequeue();
    }

    public Tetromino[] Preview(int count) => next.Take(count).ToArray();

    private void Refill()
    {
        Tetromino[] bag = { new IShape(), new OShape(), new TShape(), new SShape(),
                            new ZShape(), new JShape(), new LShape() };
        for (int i = bag.Length - 1; i > 0; i--)     // Fisher–Yates 섞기
        {
            int j = rng.Next(i + 1);                 // 0 ~ i 중 하나
            (bag[i], bag[j]) = (bag[j], bag[i]);
        }
        foreach (var piece in bag) next.Enqueue(piece);
    }
}
```

### 3-3. 한눈에 정리

| 이름 | 구분 | 쓰는 곳 | 시간 복잡도 | 한 줄 이유 |
| --- | --- | --- | --- | --- |
| `int[20, 10]` + `int[20]` | 자료구조 | `Board` | 칸 O(1), 줄 확인 O(1) | 크기가 정해진 격자 |
| `Queue<Command>` | 자료구조 | `TetrisGame.commands` | O(1) | 누른 순서대로 처리 |
| `Queue<Tetromino>` | 자료구조 | `PieceBag.next` | O(1) | 미리보기 순서대로 나온다 |
| 충돌 검사 | 알고리즘 | `Board.CanPlace` | O(4) | 옮겨 보고 안 되면 되돌린다 |
| 배열 회전 | 알고리즘 | `Tetromino.RotateCW` | O(n²), n ≤ 4 | 네 방향 모양을 계산으로 |
| 줄 지우기 (read · write) | 알고리즘 | `Board.ClearLines` | O(200) | 한 번 훑어 남길 줄만 내린다 |
| 7-bag (Fisher–Yates) | 알고리즘 | `PieceBag.Refill` | O(7) | 공정하게 섞고 가뭄을 막는다 |

---

## 4. 참고 자료

- 그림 1: (직접 캡처한 화면의 출처를 적는다)
- 그림 2~8: 이 문서를 위해 직접 그린 그림
- 테트리스 가이드라인 (Tetris Guideline): 10 × 20 보드, 7종 블록, 7-bag, SRS 회전 규칙
- C# 코드: .NET 10 콘솔 프로젝트에서 컴파일 · 실행해 확인 (회전 결과, 떨어진 두 줄 지우기, 봉지마다 7종 한 번씩)
