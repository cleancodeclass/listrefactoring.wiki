## CleanCode 란 무엇인가?
> _**I like my code to be elegant and efficient.**_ 
> The logic should be straightforward and make it hard for bugs to hide, 
> the dependencies minimal to ease maintenance, 
> error handling complete according to an articulated strategy, 
> and performance close to optimal so as not to tempt people 
> to make the code messy with unprincipled optimizations. 
> _**Clean code does one thing well.**_

Bjarne Stroustrup, inventor of C++:

> _**Clean code is simple and direct.**_ 
> Clean code reads like well-written prose. 
> _**Clean code never obscures the designers’ intent **_
> but rather is full of crisp abstractions and straightforward lines of control.

Grady Booch, 
author of Object-Oriented Analysis 
and Design with Applications

>_**모든 팀원이 이해(understandability)하기 쉽도록 작성된 코드**_
>* 의존성이 적어 단순하고, 테스트코드로 검증된 코드
>* 코드를 해석하는 시간과 수정하는 시간의 비율은 10(read) : 1 (write)
>* 대부분의 결함은 기존 코드 수정 시에 발생되므로 이해하기 쉬운 코드는 오류의 위험을 최소화함

## Clean Code의 주요 원칙
https://www.planetgeek.ch/wp-content/uploads/2014/11/Clean-Code-V2.4.pdf


## 쉬어가는 퀴즈 타임!
### java.util.Arrays.binarySearch() 메소드입니다. 이 코드는 언제나 잘 동작할까요?
<pre><code>
public static int binarySearch(int[] a, int key) {
    int low = 0;
    int high = a.length - 1;
    while (low <= high) {
        int mid = (low + high) / 2;
        int midVal = a[mid];

        if (midVal < key)
            low = mid + 1;
        else if (midVal > key)
            high = mid - 1;
        else
            return mid; // key found
    }
    return -(low + 1); // key not found.
}
</code></pre>

### 개선된 코드입니다.
<pre><code>
    public static int binarySearch(int[] a, int key) {
        return binarySearch0(a, 0, a.length, key);
    }
    private static int binarySearch0(int[] a, int fromIndex, int toIndex,
                                     int key) {
        int low = fromIndex;
        int high = toIndex - 1;

        while (low <= high) {
_**            int mid = (low + high) >>> 1;( 또는 int mid = low + ((high - low) / 2);)**_
            int midVal = a[mid];

            if (midVal < key)
                low = mid + 1;
            else if (midVal > key)
                high = mid - 1;
            else
                return mid; // key found
        }
        return -(low + 1);  // key not found.
    }
</code></pre>

Binary Search 알고리즘은 1946년 만들어졌는데(published), 해당 버그는 20년이 지난 1962년에 발견됨.
심지어, JDK bug 수정도 2006년에서야 적용되었고, 아직도 많은 언어들이 해당 버그를 갖고 있음

## Clean Code의 주요 영역
1. Naming
* 의도를 분명히 밝혀 Naming 하라
* *   변수나 함수의 클래스의 존재의 이유와 사용방법등을 알기 쉽게 작성해야 한다
* *   코드가 하는 일을 짐작하기 쉽게 작성해야 한다
<pre><code>
//나쁜 예
int d; // 경과 시간
// d는 아무런 의미가 드러나지도 않으며 경과시간이나 날짜 수라는 느낌도 들지 않는다.

//좋은 예
int elapsedTimeInDays;
int daysSinceCreation;
int fileAgeInDays;
// 해당 변수가 어떠한 역할을 하는지 알기 쉽다.
</code></pre>
* 잘못된 정보를 피해서  Naming 하라.
** Naming 시에 잘못된 의미를 담은 단어를 사용해서는 안된다.
** 서로 흡사한 이름이를 사용하지 않도록 주의한다.

