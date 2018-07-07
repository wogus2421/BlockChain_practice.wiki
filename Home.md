# Dapp 관련한 간단한 예제
* 조건
    * 16마리의 애완동물에 대한 정보를 가지고 있다.
    * pet shop에서 입양되는 애완동물과 Ethereum 주소를 연관시키는 Dapp이 목표이다.
    * 기본 웹사이트의 구조, style을 제공한다(예제에 구현되어있다)
    * front-end 로직과 smart-contract 를 작성하면 완성되는 형식이다.

## 개발환경
* 다음의 것들은 깔려있어야 한다.
    * Node.js LTS_ver, npm
    * Git
    * Truffle
    * Ganache

## 시작
* tuffle을 이용하여 truffle 프로젝트를 생성한다
    * truffle unbox (box_name) 를 이용하여 생성한다. 이 경우 예제에 필요한 것들이 같이 생성된다.
    * truffle init 을 통하여 truffle 박스를 만든다(init을 이용할 경우 빈 프로젝트만 생성된다)

* 만들어진 box의 구조는 다음과 같다.
    * contracts/ : smart contract를 위한 solidity파일을 저장하는 장소. Migrate.sol이라는 파일이 이미 존재한다.
    * Migrations/ : truffle에서 smart contract 배포를 처리하기 위해 이용하는 시스템. 변경사항을 추적하는 추가적 smart contract이다
    * test/ : smart contract의 테스트 코드 JS와 Solidity 모두 가능하다.
    * truffle.js : truffle 설정파일

## smart contract 작성
* 다음과 같은 Adoption.sol 파일을 추가하였다.
```Solidity
pragma solidity ^0.4.17;
contract Adoption {
  address[16] public adopters;
  function adopt(uint petId) public returns (unit) {
    require(petId >= 0 && petId <= 15);
    adopters[petId] = msg.sender;
    return petId;
  }
  function getAdopters() public view returns (address[16]){
    return adopters;
  }
}
```