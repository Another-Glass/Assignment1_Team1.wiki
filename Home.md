# Base URI: [http://54.180.139.105:3000](http://54.180.139.105:3000)
>개발자: 박상수, 김성연, 최준호

## 사용자


**[회원가입](https://github.com/Another-Glass/Assignment1_Team1/wiki/1-1.-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)**

```
|__ 입력값 확인
|__ 비밀번호 불일치 확인
|__ 중복된 이메일 확인
```


**[로그인](https://github.com/Another-Glass/Assignment1_Team1/wiki/1-2.-%EB%A1%9C%EA%B7%B8%EC%9D%B8)**

```
|__ 입력값 확인
|__ 비밀번호 불일치 확인 
|__ 토큰 생성
```

<br>

## 게시판

**[게시글 생성](https://github.com/Another-Glass/Assignment1_Team1/wiki/2-1.-%EA%B2%8C%EC%8B%9C%EA%B8%80-%EC%83%9D%EC%84%B1)**

```
|__ 헤더 토큰 유무 확인
|__ 헤더 토큰 유효성 확인
|__ 입력값 확인 
```

**[게시글 상세 조회](https://github.com/Another-Glass/Assignment1_Team1/wiki/2-2.-%EA%B2%8C%EC%8B%9C%EA%B8%80-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C)**

```
|__ 입력값 확인
|__ 게시글 유무 확인
```

**[게시글 수정](https://github.com/Another-Glass/Assignment1_Team1/wiki/2-3.-%EA%B2%8C%EC%8B%9C%EA%B8%80-%EC%88%98%EC%A0%95)**

```
|__ 헤더 토큰 유무 확인
|__ 헤더 토큰 유효성 확인
|__ 입력값 확인
|__ 게시글 유무 확인
|__ 게시글 권한 확인
```

**[게시글 삭제](https://github.com/Another-Glass/Assignment1_Team1/wiki/2-4.-%EA%B2%8C%EC%8B%9C%EA%B8%80-%EC%82%AD%EC%A0%9C)**

```
|__ 헤더 토큰 유무 확인
|__ 헤더 토큰 유효성 확인
|__ 입력값 확인
|__ 게시글 유무 확인
|__ 게시글 권한 확인
```

**[게시글 목록 조회](https://github.com/Another-Glass/Assignment1_Team1/wiki/2-5.-%EA%B2%8C%EC%8B%9C%EA%B8%80-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)**

```
|__ 입력값 확인
```

**[게시글 검색 조회](https://github.com/Another-Glass/Assignment1_Team1/wiki/2-6.-%EA%B2%8C%EC%8B%9C%EA%B8%80-%EA%B2%80%EC%83%89-%EC%A1%B0%ED%9A%8C)**

```
|__ 입력값 확인
```

<br>

## 댓글

**[댓글 생성](https://github.com/Another-Glass/Assignment1_Team1/wiki/3-1.-%EB%8C%93%EA%B8%80-%EC%83%9D%EC%84%B1)**

```
|__ 입력값 확인
|__ 게시글 유무 확인
```

**[댓글 조회](https://github.com/Another-Glass/Assignment1_Team1/wiki/3-2.-%EB%8C%93%EA%B8%80-%EC%A1%B0%ED%9A%8C)**

```
|__ 입력값 확인
|__ 게시글 유무 확인
|__ 댓글 pagination
```

**[대댓글 생성](https://github.com/Another-Glass/Assignment1_Team1/wiki/3-3.-%EB%8C%80%EB%8C%93%EA%B8%80-%EC%83%9D%EC%84%B1)**

```
|__ 입력값 확인
|__ 게시글 유무 확인
|__ 댓글 유무 확인
```


**[대댓글 조회](https://github.com/Another-Glass/Assignment1_Team1/wiki/3-4.-%EB%8C%80%EB%8C%93%EA%B8%80-%EC%A1%B0%ED%9A%8C)**

```
|__ 입력값 확인
|__ 댓글 유무 확인
|__ 대댓글 pagination
```

**[댓글/대댓글 수정](https://github.com/Another-Glass/Assignment1_Team1/wiki/3-5.-%EB%8C%93%EA%B8%80-%EB%8C%80%EB%8C%93%EA%B8%80-%EC%88%98%EC%A0%95)**

```
|__ 헤더 토큰 유무 확인
|__ 헤더 토큰 유효성 확인
|__ 입력값 확인
|__ 댓글 유무 확인
|__ 댓글 권한 확인
```

**[댓글/대댓글 삭제](https://github.com/Another-Glass/Assignment1_Team1/wiki/3-6.-%EB%8C%93%EA%B8%80-%EB%8C%80%EB%8C%93%EA%B8%80-%EC%82%AD%EC%A0%9C)**

```
|__ 헤더 토큰 유무 확인
|__ 헤더 토큰 유효성 확인
|__ 입력값 확인
|__ 댓글 유무 확인
|__ 댓글 권한 확인
```
