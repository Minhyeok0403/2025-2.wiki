## 1. 연산자 (Operators)
#### 산술 연산자
- `+`, `-`, `*`, `/`, `%`
>숫자 계산할 때 사용

```
int a = 10, b = 3;
Console.WriteLine(a + b); // 13 (덧셈)
Console.WriteLine(a - b); // 7  (뺄셈)
Console.WriteLine(a * b); // 30 (곱셈)
Console.WriteLine(a / b); // 3  (정수 나눗셈)
Console.WriteLine(a % b); // 1  (나머지)
```

#### 증감 연산자
- `--`, `++`
>변수 값을 1 증가(++), 1 감소(--)

```
int x = 5;
Console.WriteLine(++x); // 6 (먼저 증가 후 출력)
Console.WriteLine(x--); // 6 (출력 후 감소, 이제 x는 5)
```

#### 관계/비교 연산자
- `==`, `!=`, `<`, `>`, `<=`, `>=`
>두 값을 비교하여 true / false 반환

```
int n = 7;
Console.WriteLine(n > 5);  // true
Console.WriteLine(n == 7); // true
Console.WriteLine(n != 10); // true
```

#### 논리 연산자
- `&& (AND)`, `|| (OR)`, `! (NOT)`
>조건식을 묶어서 판단

```
int score = 85;
bool pass = (score >= 60) && (score <= 100);
Console.WriteLine(pass); // true
```

#### 대입 연산자
- `=`, `+=`, `-=`, `*=`, `/=`, `%=`
> - 기본 대입 (=) : 오른쪽 값을 왼쪽 변수에 저장
> - 복합 대입 (+=, -=, …) : 기존 값에 연산 후 다시 대입

```
int a = 10;   // = : 10을 a에 저장
a += 5;       // a = a + 5 → a는 15
a -= 3;       // a = a - 3 → a는 12
a *= 2;       // a = a * 2 → a는 24
a /= 4;       // a = a / 4 → a는 6
a %= 5;       // a = a % 5 → a는 1
Console.WriteLine(a); // 1
```

#### 조건(삼항) 연산자
- `? :`
```
조건식 ? 참일_때_값 : 거짓일_때_값
```
>조건에 따라 다른 값 선택

```
int num = 9;
string result = (num % 2 == 0) ? "짝수" : "홀수";
Console.WriteLine(result); // 홀수
```


## 2. 제어문 (Control Statements)
#### 조건문 
- `if` / `else if` / `else`
>조건에 따라 다른 코드 실행

```
int temp = -3;
if (temp > 0)
    Console.WriteLine("양수");
else if (temp < 0)
    Console.WriteLine("음수");
else
    Console.WriteLine("0");
```

- `switch`
>값에 따라 여러 경우 중 하나 선택

```
int day = 3;
switch (day)
{
    case 1: Console.WriteLine("월요일"); break;
    case 2: Console.WriteLine("화요일"); break;
    case 3: Console.WriteLine("수요일"); break;
    default: Console.WriteLine("기타 요일"); break;
}
```


## 3. 루프 (Loops)
- `for`
>정해진 횟수만큼 반복

```
for (int i = 1; i <= 5; i++)
{
    Console.WriteLine(i); // 1 2 3 4 5
}
```

- `while`
>조건이 참일 동안 반복

```
int i = 1;
while (i <= 5)
{
    Console.WriteLine(i);
    i++;
}
```

- `do ... while`
>조건을 나중에 검사 → 최소 1번은 실행됨
```
int j = 1;
do
{
    Console.WriteLine(j);
    j++;
} while (j <= 5);
```

- `foreach`
>배열이나 리스트 같은 컬렉션의 모든 원소를 순회

```
string[] names = { "Kim", "Lee", "Park" };
foreach (string name in names)
{
    Console.WriteLine(name);
}
```

## 4. 루프 제어 키워드
- `break`
>루프를 완전히 종료

```
for (int k = 1; k <= 10; k++)
{
    if (k == 5) break;
    Console.WriteLine(k); // 1 2 3 4
}
```

- `continue`
>이번 반복만 건너뛰고 다음 반복으로 진행

```
for (int k = 1; k <= 5; k++)
{
    if (k == 3) continue;
    Console.WriteLine(k); // 1 2 4 5
}
```

- `return`
> - 메서드 실행 즉시 종료, 값을 호출한 곳으로 돌려줌
> - `void` 메서드에서도 그냥 `return;`만 쓰면 함수 끝냄

```
int Square(int x) {
    return x * x; // 값 반환
}

void Check(int n) {
    if (n < 0) return; // 그냥 종료
    Console.WriteLine(n);
}
```

