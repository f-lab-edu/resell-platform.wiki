# 소개 
**요약**: 팀의 코딩 규약을 저장하는 공간. 

**존재 이유**: 다수의 팀원들이 있는 **팀에서는 문서로 소통 하는 것이 효율적**이기 때문에 Coding convention을 작성하기로 결정.

**WHY WIKI**: Notion 등 여러 방식이 있지만, **학습을 위한 프로젝트**이기 때문에 프로젝트 관련 문서를 **Github에 전부 모아 놓는 것이 좋다**고 판단하여 WIKI에 작성.

**구성 방식**: 편의를 위해 Layer architecture를 사용한 애플리케이션의 패키지 구조를 그대로 활용.

**작성 규칙**
1. 규약이 적용될 클래스의 Layer architecture 상 **최상위 폴더(Controller, Service 등)** 에 작성 
2. 모든 규약은 **1,2,3 번호 순**으로 매긴다. 중간 점을 활용하는 것 보다 **숫자가 소통하기 좋기 때문**.

<br>

# Grammer

<br>

# Common
1. 모든 응답 데이터는 ThreadLocalStandardResponseBucketHolder에 저장.
    - StandardResponseConvertFilter가 Holder 내에 있는 StandardResponse를 http body에 삽입함.
    - Filter는 응답 데이터를 최종적으로 http body에 넣어주기 때문에 Order(1)을 유지해야함.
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