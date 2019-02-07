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
  - 변수나 함수의 클래스의 존재의 이유와 사용방법등을 알기 쉽게 작성해야 한다
  - 코드가 하는 일을 짐작하기 쉽게 작성해야 한다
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
  - Naming 시에 잘못된 의미를 담은 단어를 사용해서는 안된다.
  - 서로 흡사한 이름이를 사용하지 않도록 주의한다.
<pre><code>
//나쁜 예
//계정 그룹을 표현하고자 했지만 List의 의미가 잘못 전달될 수 있다.
 accountList
//흡사한 이름은 혼동을 줄수 있다.
 XYZControllerForEfficientHandllingOfStrings , XYZControllerForEfficientStorageOfStrings (구분이 쉽지 않다)

//좋은 예
//계정 그룹을 표현한다면 
 accountGroup, bunchOfAccouns, 혹은 단순히 accounts 라고 명명한다.
</code></pre>
2. Method
* 함수는 한가지 역할만을 수행해야 한다.
  - 함수는 한 가지를 해야 한다. 그 한 가지를 잘 해야 한다. 그 한 가지만을 해야 한다.
  - 이 부분에서 문제가 된다면, 그것은 그 '한 가지'가 무엇인지 알기가 어렵다는 점이다.
  - 이에 대해 간단한 팁을 주자면, 지정된 함수 이름 아래서 추상화 수준이 하나인 단계만 수행한다면 그 함수는 한가지 작업만 한다고 볼 수 있다.
  - 어쨋거나 우리가 함수를 만드는 이유는 큰 개념을 다음 추상화 수준에서 여러 단계로 나눠 수행하기 위해서가 아니던가.
  - 따라서 함수가 '한 가지'만 하는지 판단하려면 해당 함수 내에서 의미 있는 이름으로 다른 함수를 추출할 수 있다면 그 함수는 여러 작업을 하는 셈이다.
* Switch보다 다형성(polymorphism) 사용
  - switch 문은 작게 만들기 어렵다. 또한 '한 가지' 작업만 하는 switch 문도 만들기 어렵다. 본질적으로 switch 문은 N가지를 처리한다.
<pre><code>
public Money calculatePay(Employee e) throws InvalidEmployeeType {
    switch (e.type) {
        case COMMISSIONED:
            return calculateCommissionedPay(e);
        case HOURLY:
            return calculateHourlyPay(e);
        case SALARIED:
            return calculateSalariedPay(e);
        default:
            throw new InvalidEmployeeType(e.type);
    }
}
</code></pre>
위 함수에는 몇 가지 문제가 있다. 첫째, 함수가 길다. 새 직원 유형을 추가하면 더 길어진다. 둘째, '한 가지' 작업만 수행하지 않는다.
세째, SRP(Single Responsibliity Principle)를 위반한다. 코드를 변경할 이유가 여럿이기 때문이다. 네째, OCP(Open Closed Principle)를 위반한다.
새 직원 유형을 추가할 때마다 코드를 변경하기 때문이다. 하지만 아마 가장 심각한 문제라면 위 함수와 구조가 동일한 함수가 무한정 존재한다는 사실이다.

이 문제를 해결한 코드가 아래 코드 이다. 아래 코드는 switch 문을 추상 팩토리에 꽁꽁 숨긴다. 아무에게도 보여주지 않는다.

팩토리는 switch 문을 사용해 적절한 Employee 파생 클래스의 인스턴스를 생성한다.; calculatePay, isPayday, deliverPay 등과 같은 함수는 Employee 인터페이스를 거쳐 호출된다.

그러면 다형성으로 인해 실제 파생 클래스의 함수가 실행된다.

<pre><code>

public abstract class Employee {

    public abstract boolean isPayday();

    public abstract Money calculatePay();

    public abstract void deliverPay(Money pay);

}

  

public interface EmployeeFactory {

    public Employee makeEmployee(EmployeeRecord r) throws InvalidEmployeeType;

}

  

public class EmployeeFactoryImpl implements EmployeeFactory {

    public Employee makeEmployee(EmployeeRecord r) throws InvalidEmployeeType {

        switch (r.type) {

            case COMMISSIONED:

                return new CommissionedEmployee(r);

            case HOURLY;

                return new HourlyEmployee(r);

            case SALARIED:

                return new SalariedEmployee(r);

            default:

                throw new ImvalidEmployeeType(r.type);

        }

    }

}
</code></pre>


