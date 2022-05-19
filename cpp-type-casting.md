TODO

static_cast : 실제 객체가 해당 타입이 아니라도 항상 성공하므로 위험
compile-time에 처리하기 때문에 overhead가 없음. 해당 객체가 확실하다면 static을 쓰는 것이 바람직함
dynamic_cast : 실제 객체가 해당 타입일 때만 성공. 아니면 0(nullptr) 반환
=> run-time에 처리하므로 overhead 큼
=> 사용을 위해서는 가상함수가 하나 이상 있어야 함(type 조사 시 가상함수 테이블을 쓰기 때문)
=> 가상함수 테이블에 자식의 type에 대한 정보를 넣어 놓음