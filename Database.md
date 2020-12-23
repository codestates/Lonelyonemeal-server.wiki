## Schema

![alt text](https://github.com/codestates/Lonelyonemeal-server/blob/dev/Markdown/Schema.png?raw=true)

### Schema Description

* users: 유저들의 정보를 담고 있는 테이블. 비밀번호는 암호화(Hashing)후 저장
* resultRecipe: 메인페이지에서 재료 선택 후 출력될 레시피들의 정보를 담고 있는 테이블
* recipeLog: 마이페이지에서 저장해논 레시피를 불러올 수 있게 해당 정보를 담고 있는 테이블 / 1:N 관계