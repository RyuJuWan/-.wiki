쿼리를 작성하다보면 updat, delete, insert 의 결과 값은 int로 받는 경우가 있다.
이런 경우 각각은 어떤 값일까?

1. insert - 삽입된 행의 갯수
2. update - 수정에 성공한 행의 갯수 (실패시 0을 반환)
3. delete - 삭제한 행의 갯수
