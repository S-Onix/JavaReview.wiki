## 연산자
- 산술, 자동증감, 동등비교, 논리, 삼항, 할당 연산자
- 산술 연산자 : +,-,*,/,%
```
int a = 10 + 20;
int b = 10 % 5;
```
- 증감연산잔 : ++, --
- 동등비교, 관계연산자 : !=, ==, >, <
- 논리연산자 : &&(and), ||(or)
- 삼항연산자 : a = a>10 ? 1 : 3;
- 할당연산자 : a = b; 오른촉에 있는 값을 좌측의 변수로 이동

## 단축키
- main 작성후 ctrl+space 자동으로 main 메소드 생성
- ctrl + shift + o : 자동임포트

## 제어문
- 상황을 판단하여 true, false를 반환함
- if문, else if문
```
int a = 11;
int b;
if(a > 10){
    a-=1;
}else if (a == 10){
    a = 15;
}else
    b = a;
```

- switch : 여러가지 조건을 연달아 사용 가능

```
Scanner scan = new Scanner(System.in);

int a = scan.nextInt();
switch(a){
    case 0 :
         System.out.println("a 입니다.");
         break;
    case 1 :
         System.out.println("a 입니다.");
         break;
    case 2 :
         System.out.println("a 입니다.");
         break;
    default :
         break;
}
```

## 루프문
- 규칙에 의한 반복적인 연산
```
int sum = 0;
for(int i = 0 ; i < 10 ; i ++){
    sum += i;
}
```
- while 문
```
int i = 0;
while(true){
     if(i > 10)
         break;
     i++;
}
```
