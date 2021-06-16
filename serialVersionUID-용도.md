먼저 직렬화
자바에서 직렬화란 자바의 객체를 바이트의 배열로 변환을 해서 파일이나, 메모리, 데이터베이스 등이 저장을 하는 과정을 말합니다.
저장된 것을 다시 객체로 변화하는 과정은 역직렬화라고 합니다.

serialVersionUID는 직렬화 를 할때 사용한다.
보통 IDE에서 Serializable 인터페이스를 구현하면 serialBersionUID 값을 할당 하라고 한다.
그럼 serialBersionUID는 무엇이고 왜 할당 해야 할까?

serializable을 상속하는 class의 경우 class의 versioning 용도로 serialVersionUID변수를 사용한다.
이때 serivalVersionUID값을 명시적으로 지정하지 않으면 
compoler가 계산한 값을 부여하는데 serializable Class 또는 outer class 에 변경이 있으면 serialVersionUID 값이 바뀌게 된다.
잠재적인 문제는 seriallize 할때와 Deserialize 할때의 serialBersionUID 값이 다르면 invalidClassExceptions이 발생하여 저장된 값을 객체로 Restre 할수 없다.


1. serialVersioUID 를 지정하지 않으면 컴파일러가 계산한 값을 부여한다. 그렇다면 컴파일러에 딸라 할당되는 값이 다를 수 있다는 뜻
2. 컴파일러는 serializable class혹은 outer class를 참고 하여 만들기 때문에 만약 클래스에 변경이 있으면 serialVersionUID도 변경이 있을수 있다.

참고1. https://m.blog.naver.com/writer0713/220922099055
참고2. https://blog.naver.com/kkson50/220564273220

