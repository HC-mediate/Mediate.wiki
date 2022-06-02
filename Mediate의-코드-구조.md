혹시나 협업하게 된다면 코드를 보지 않고 전체적인 기능을 이해하기 위해 문서로 정리합니다.
# 배경지식
## 패키지 이름으로 어떤 도메인 역할을 수행하는지 알 수 있어야 합니다.
![image](https://user-images.githubusercontent.com/25299428/171565849-61a07ae3-da13-4c54-a3db-89c9ab48b85f.png)
### 패키지 구조 설명
annotation: 도메인에서 사용하는 어노테이션

application: 도메인의 비즈니스 로직

controller: 도메인에 요청하기 위한 컨트롤러

domain: 도메인 엔티티 및 종속된 파생 클래스

infra: 특정 기술에 종속된 구현체

resolver: 스프링의 Argument Resolver를 관리

scheduler: 도메인에 종속된 스케줄러들의 모음 

## 한 서비스가 여러 서비스를 참조해야 하는 상황
퍼사드 패턴을 통해 공통 인터페이스를 정의합니다. 자칫 한 서비스에서 여러 레포지토리를 참조하여 억지로 쿼리 결과를 합칠 수도 있는데, 이 방식은 좋지 못한 방식입니다. 단일 책임 원칙에 위배되기 때문입니다. 따라서 다음과 같이 생각해 볼 수 있습니다.

![image](https://user-images.githubusercontent.com/25299428/171566265-74b9492a-217d-4751-9806-2293fd22af7e.png)

query, command는 조회와 수정, 삭제, 생성의 역할로 구분합니다.

이 방식의 좋은 점은 도메인 서비스가 비즈니스 로직으로 추상화 되어 있기 때문에 스프링에서 제공하는 다양한 기술을 접목시킬 수 있습니다. 대표적으로 스프링 AOP나 캐싱을 서비스 레이어에 걸 수 있습니다. 아래 코드를 예시로 들어보겠습니다.

![image](https://user-images.githubusercontent.com/25299428/171567658-5d35a686-fba9-4ac2-93b2-93febebfa6b5.png)

1. accountService, tutorService, tuteeService 입장에서 email로 엔티티를 조회하는 로직은 재사용될 수 있는 로직입니다.

2. 유저의 이메일을 key로 하여 캐싱을 수행할 수도 있습니다.