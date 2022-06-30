# 소개 
**요약**: 팀의 코딩 규약을 저장하는 공간. 

**존재 이유**: 다수의 팀원들이 있는 **팀에서는 문서로 소통 하는 것이 효율적**이기 때문에 Coding convention을 작성하기로 결정.

**WHY WIKI**: Notion 등 여러 방식이 있지만, **학습을 위한 프로젝트**이기 때문에 프로젝트 관련 문서를 **Github에 전부 모아 놓는 것이 좋다**고 판단하여 WIKI에 작성.

**구성 방식**: 편의를 위해 Layer architecture를 사용한 애플리케이션의 패키지 구조를 그대로 활용.

**작성 규칙**
1. 규약이 적용될 클래스의 Layer architecture 상 **최상위 폴더(Controller, Service 등)** 에 작성 
2. 모든 규약은 **1,2,3 번호 순**을 마크 다운 내에서 계층적으로 작성. 중간 점을 활용하는 것 보다 **숫자가 소통하기 좋기 때문**.
    - 1,2,3을 마크 다운으로 계층적으로 작성하면 1,i,a로 나타남.



<br>

# Grammer

<br>

# Common
1. JWT
    1. **client -> server**: Access token 전달
    2. **client -> server**: Refresh token 전달
        1. 헤더 사용: Authorization: Bearer (token_type) (token)
    3. **server -> client**: Access token 만료 오류 전달
    4. **server -> client**: Refresh token 만료 오류 전달
        1. 헤더 사용:  https://www.rfc-editor.org/rfc/rfc6750#section-3
        2. realm 사용x, error 필수, error_description 필수
    5. **server -> client**: 새로운 Access token, 새로운 Refresh token 전달
        1. https://www.rfc-editor.org/rfc/rfc6749#section-5.1
        2. expires_in 필수, refresh_token 필수, scope 사용x


<br>

# Controller

<br>

# Service
1. 비밀번호 암호화는 서비스 레이어에서 진행한다. 암호화는 비즈니스 로직이기 때문.

<br>

# Repository

<br>

# Domain

<br>

# Resources

<br>

# Test

<br>