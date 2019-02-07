## Refactoring 이란 무엇인가?
* 기능은 그대로 동작하도록 두고, 소프트웨어 내부를 수정하는 작업 
  - 제대로 실행되나 구조가 완전하지 못한 코드를 대상으로 작업
  - 코드를 이해하고 수정하기 더 쉽도록 소프트웨어 내부를 변경
  - 겉으로 드러나는 기능에는 영향을 주지 않음
  - 기능이 변하지 않는다는 것을 증명해주는 테스트 코드가 반드시 필요!

## 왜 Refactoring을 하는가?
* 소프트웨어 설계가 개선되니까 : 중복된 코드가 없어지면서 설계가 개선된다.
* 소프트웨어 이해가 더 쉬워지니까 : 코드가 깔끔해져 빠르게 파악하고 수정할 수 있다.
* 버그를 찾기가 더 쉬워지니까 : 프로그램 구조의 단순∙명료화로 버그 원인을 쉽게 찾는다.
* 프로그래밍 속도가 빨라지니까 : 깔끔한 설계로 소프트웨어 개발속도가 높아진다.

## 언제 리팩토링을 하는가?
* 작정하고 따로 시간을 내서 하는 것이 아닌 일상적으로 하는 것이 좋다.
  - 기능을 추가할 때
  - 버그를 수정할 때
  - 코드리뷰를 할 때
* 개발 중에 능률을 높이기 위해서 틈틈히 하는 것이다.
  - 코드를 알아보기 힘들 때
  - 중복된 로직이 들어있을 때
  - 추가 기능을 넣어야 해서 레거시 코드를 변경해야 할 때
  - 조건문 구조가 복잡할 때

## 리팩토링 방법
* Find some code that “smells”
* Determine how to simplify this code
* Make the simplifications
* Run tests to ensure things still work correctly
* Repeat the simplify/test cycle until the smell is gone

## 코드 스멜(Code Smell)
* 코드에서 더 심오한 문제를 일으킬 가능성이 있는 프로그램 소스 코드의 증상
  - 코드 스멜인지 아닌지의 여부를 결정하는 일은 주관적인 것
  - 언어와 개발자, 개발 방법에 따라 다양함
  - 코드 스멜을 확인하기 위한 다양한 도구들이 있음 (PMD, FindBugs 등)
![1 duplicatedcode](https://user-images.githubusercontent.com/8435910/52395663-5fd8b280-2af2-11e9-948b-2b43fc322fb4.GIF)
![2 longmethod](https://user-images.githubusercontent.com/8435910/52395666-61a27600-2af2-11e9-9a23-e0ffb27a7e57.GIF)
![3 longparameterlist](https://user-images.githubusercontent.com/8435910/52395670-6404d000-2af2-11e9-9caf-632794041b72.GIF)
![4 divergentchange](https://user-images.githubusercontent.com/8435910/52395675-65ce9380-2af2-11e9-9353-1053c079375d.GIF)
![5 shotgunsurgery](https://user-images.githubusercontent.com/8435910/52395679-6830ed80-2af2-11e9-9155-9f67a4789635.GIF)
![6 featureenvy](https://user-images.githubusercontent.com/8435910/52395686-69fab100-2af2-11e9-8c72-4aaea9cc878d.GIF)
![7 switchstatement](https://user-images.githubusercontent.com/8435910/52395689-6bc47480-2af2-11e9-9399-9f38cda7e8b4.GIF)
![8 comment](https://user-images.githubusercontent.com/8435910/52395695-6e26ce80-2af2-11e9-93cc-ecf2e94e1a7f.GIF)





