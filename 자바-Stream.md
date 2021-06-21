배열의 원소를 가공하는데 있어 map. filter, sorted 등이 있습니다.
map 은 요소들을 특정 조건에 해당하는 값으로 변환해 줍니다.
요소들을 대, 소문자 변형 등의 작업을 하고 싶을때 사용 가능합니다.

filter 는 요소들을 조건에 따라 걸러내는 작업을 해줍니다.
길이의 제한, 특정문자포함 등의 작업을 하고 싶을때 사용 가능 합니다.

sorted 는 요소들을 정렬해주는 작업을 합니다.
요소들의 가공이 끝났다면 리턴해줄 결과를 collect를 통해 만들어 줍니다. 

## Test Set

`ArrayList<string> list = new ArrayList<>(Arrays.asList("Apple","Banana","Melon","Grape","Strawberry"));`

`System.out.println(list);`

`//[Apple, Banana, Melon, Grape, Strawberry]`

## map

리스트의 요소들을 대문자로 변경 해줍니다.

`list.stream().map(s->s.toUpperCase());`

`list.stream().map(String::toUpperCase);`

요소들을 대문자로 가공하였다면 collect를 이용하여 결과를 리턴받을 수 있고, forEach를 이용하여 바로 출력해 볼수 있습니다.

`System.out.println(list.stream().map(s->s.toUpperCase()).collect(Collectors.joining(" "))); //Apple Banana Melon Grape Strawberry`

`System.out.println(list.stream().map(s->s.toUpperCase()).collect(Collectors.toList())); //[Apple, Banana, Melon, Grape, Strawberry]`

`System.out.println(list.stream().map(String::toUpperCase).collect(Collectors.toList())); //[Apple, Banana, Melon, Grape, Strawberry]`

`list.stream().map(String::toUpperCase).forEach(s-> System.out.println(s));`

`//Apple `
`//Banana `
`//Melon `
`//Grape `
`//Strawberry`

Collectors.joining을 이용해 리스트를 조인의 기준으로 배치 할 수 있습니다. String 으로 리턴 합니다. 

Collectors.toList 를 이용해 리스트로 리턴 받을 수 있습니다.

forEach요소마다 각각 작업을 할 수 있습니다. 

## filter

filter는 요소를 틀정 기준으로 걸러낼 수 있습니다.(요소의 길이가 5 이상인 값만 뽑아 냅니다.)

`list.stream().filter(t->t.lenfth()>5);`

`System.out.println(list.stream().filter(t->t.length()>5).collect(Collectors.joining(" "))); // Banana Strawberry`

`System.out.println(list.stream().filter(t->t.length()>5).collect(Collectors.toList())); //[Banana, Strawberry]`

## sorted

리스트의 요소를 정렬합니다. 

`list.stream().sorted()`

`System.out.println(list.stream().sorted().collect(Collectors.toList())); //[Apple, Banana, Grape, Melon, Strawberry]`



출처 : https://dpdpwl.tistory.com/81






