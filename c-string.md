	• 문자열길이 계산 함수

1번부터 5번까지 코드가 축소되는 과정을 보여준다.
6번  방식은 n에 관련된 연산이 없기 때문에 연산시간이 가장 빠르다.

	1. 
	size_t strlen(const char *s)
	{
		size_t n;
	
		for(n=0 ; *s != '\0'; s++)
			n++;
		return n;
	}

	2.
	size_t strlen(const char *s)
	{
		size_t n = 0;
	
		for(; *s != '\0'; s++)
			n++;
		return n;
	}
	
	3.
	size_t strlen(const char *s)
	{
		size_t n = 0;
	
		for(; *s; s++)
			n++;
		return n;
	}
	4.
	size_t strlen(const char *s)
	{
		size_t n = 0;
	
		for(; *s++;)
			n++;
		return n;
	}

	5.
	size_t strlen(const char *s)
	{
		size_t n = 0;
	
		while(*s++)
			n++;
		return n;
	}
	
	6.
	size_t strlen(const char *s)
	{
		const char *p = s;
	
		while(*s)
			s++;
		return s-p;
	}


	• 문자열 복사 함수
	
	1.
	char* strcat(char *s1, const char *s2)
	{
		char *p = s1;
		
		while(*p !=  '\0')
			p++;
		whlie(*s2 != '\0'){
			*p  = *s2;
			p++;
			s2++;
		}
		
		*p = '\0';
		return s1;
	}
	
	2.
	char* strcat(char *s1, const char *s2)
	{
		char *p = s1;
		
		while(*p)
			p++;
		whlie(*p++ = *s2++)
		;
		
		return s1;
	}
