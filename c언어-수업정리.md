# 20250331 5week 수업 정리

### 오늘 수업
```c
#include <stdio.h>
int main()
{
	int n = 10;
	printf("%p, %d\n", &n, n);
}
#include <stdio.h>
int main()
{
	int n = 10;
	printf("%p, %d\n",&n, n);
	printf("%p, %d\n", &n + 1, n + 1);

	
	}
#include <stdio.h>
int main()
{
	printf("hello\n");

}
#include <stdio.h>
int main()
{
	int n1 = 1;
	int n2 = 2;
	printf("%d + %d =%d\n", 1, 2, 3);
	printf("%d + %d =%d\n", 1, 2, 1 + 2);
}


#include <stdio.h>
int main()
{
	int n = 0;
	printf("%d,%d\n", sizeof(int), sizeof(n));

}
#include <stdio.h>
int main()
{
char c = 10;
short s == 10;
int n = 10;
long 1=0;
float f + 10;
double d = 10;
printf("%d,%d'\n", sizeof(char), sizeof(c) );
printf("%d,%d'\n", sizeof(short), sizeof(s) );
printf("%d,%d'\n", sizeof(int), sizeof(n) );
printf("%d,%d'\n", sizeof(long), sizeof(1) );
printf("%d,%d'\n", sizeof(float), sizeof(f) );
printf("%d,%d'\n", sizeof(double), sizeof(d) );
}
```
#### 제어문
```c
c++에서 1은 참 0은 거짓
#include <stdio.h>
int main()
{
	if (1)
	{
		printf("Hello True\n");
	}
	
	}

#include <stdio.h>
int main()
{
	if (1)
	{
		printf("Hello True\n");
	}
	if (0)
	{
		printf("Hello False\n");
	}
	}

#include <stdio.h>
int main()
{
	if (1)
	{
		printf("Hello True\n");
	}
	else
	
	{
		printf("Hello False\n");
	}
	}

#include <stdio.h>
int main()
{
	int a = 10;
	int b= 20;
	if (a<b)
	{
		printf("Hello True\n");
	}
	else
	{
		printf("Hello False\n");
	}
	}

#include <stdio.h>
int main()
{
	switch (1)
	{
	case 1:
		printf("Hello : %d\n", 1);
		break;
	case 2:
		printf("Hello : %d\n", 1);
		break;
	case 3:
		printf("Hello : %d\n", 1);
		break;
        default:
	printf("default\n");
	break;
	
	}
	}
#include <stdio.h>
#include <conio.h>
int main()
{
	switch ( _getch() - '0')
	{
	case 1:
		printf("Hello : %d\n", 1);
		break;
	case 2:
		printf("Hello : %d\n", 1);
		break;
	case 3:
		printf("Hello : %d\n", 1);
		break;
	default:
		printf("default\n");
		break;
	}
	} 
#include <stdio.h>

int main()
{
	for (int i = 1; i <= 5; ++i)
	{
	printf("Hello\n");

}
}
;이 2개면 문장은 3개
int i =1는 초기화함수
i<=5 는 조건문

#include <stdio.h>

int main()
{
	for (int i = 1; i <= 5; ++i)
	{
		printf("hello : %d\n", i);

}
}
#include <stdio.h>

int main()
{
	for (int i =0; i<5; ++i)
	{
		printf("[%d] : %d\n", i, i + 1);


}
}
#include <stdio.h>
#include <conio.h>
int main()
{

	while(1)
	{
		printf("문자 입력 (종료:(q) :");
		char c = _getch();
			if (c == 'q')
				break;
			printf("hello : %c\n", c);

}
}

#include <stdio.h>
#include <conio.h>
int main()
{
	int run = 1;
	while(run)
	{
		printf("문자 입력 (종료:(q) :");
		char c = _getch();
		if (c == 'q')
			run = 0;
			printf("hello : %c\n", c);

}
}
#include <stdio.h>
int main()
{
	for (int i =1; i <= 10; ++i)
		printf("%d\n", i);
}
2씩 짝수로 증가하게할때 
include <stdio.h>
int main()
{
	for (int i = 2; i <= 10;i =i +2)
	{
	
	printf("%d\n", i);
}
}

i를 2로 나눈 나머지
#include <stdio.h>
int main()
{
	for (int i = 2; i <= 10;i =i +1)
	{
	if(i%2 ==0)
	printf("%d\n", i);
}
}

#include <stdio.h>
int main()
{
	for (int i = 2; i <= 10;i =i +1)
	{
		if (i % 2 == 0)
			printf("even : %d\n", i);
		else
			printf("odd : %d\n", i);
}
}
#include <stdio.h>
int main()
{
	for (int i = 2; i <= 10;i =i +1)
	{
		if (i % 2 == 0)
			printf("even : %d\n", i);
		else
			printf("odd : %d\n", i);
}
	int sum = 0;
	printf("sum=%d\n", sum);
	sum=sum +1;
	printf("sum=%d\n", sum);
	sum = sum + 2;
	printf("sum=%d\n", sum);
	sum = sum + 3;
	printf("sum=%d\n", sum);

}

#include <stdio.h>
int main()
{
	
	int sum = 0;
	for (int i = 1; i <= 3; ++i)
	{
		sum = sum + i;
	}
	printf("sum=%d\n", sum);
	sum=sum +1;
	
}
```
##### 외워ㅓㅓ
수치형식= 정수, 실수 두가지뿐
정수: char 1bit
short 2bit
int 4bit
lomg 4bit
실수:double 8bit
floot 4bit
case는 break와 함께 사용

#include<conio.h>
(_getch() - '0')  은 문자를 입력하면 실행됨 (표준함수가 아니라 언더바 사용)
