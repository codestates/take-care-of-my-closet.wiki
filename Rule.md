# Team Rules

## PR 형식
[포지션] #PR number / commit message type: commit message<br>
( ex: [Client/server] #count / edit: Readme )

## Commit message
[commit message type] : simple commit message   
- commit message type 
  - feat : 새로운 기능에 대한 커밋
  - fix : 버그 수정에 대한 커밋
  - build : 빌드 관련 파일 수정에 대한 커밋
  - chore : 그 외 자잘한 수정에 대한 커밋
  - ci : CI관련 설정 수정에 대한 커밋
  - docs : 문서 수정에 대한 커밋
  - style : 코드 스타일 혹은 포맷 등에 관한 커밋
  - refactor :  코드 리팩토링에 대한 커밋
  - test : 테스트 코드 수정에 대한 커밋
  - add : 기능도 아니고 문서도 아니고 애매한 뭔가를 추가할 때
  - delete : 삭제
  - update : 버전 업데이트 
  - move : 코드나 파일 이동
  - modify : 수정
  - correct : 문법 오류, 타입 변경, 오타 등<br>
( ex: 1. fix : fix nav bar<br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. test : login server test )<br>
참고 : 1. https://beomseok95.tistory.com/328<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. https://hyeran-story.tistory.com/99

## Communication
<left>
  <table style="border-collapse: collapse">
        <tr bgcolor="#B40404" align="center" >
            <p>
                <td colspan="3" span style="color:white; font-size:20px">회의시간</td>
            </p>
        </tr>
        <tr align="center" span style="font-size:18px">
            <td>회의</td>
            <td>time</td>
            <td>쉬는시간</td>
        </tr>
        <tr align="center" span style="font-size:18px" >
            <td>1st</td>
            <td>AM 09 : 00 ~ 10 : 00</td>
            <td rowspan="3" align="center">50분 마다 10분씩</td>
        </tr>
        <tr align="center" span style="font-size:18px">
            <td>Interim check</td>
            <td>PM 17 : 30 ~ 18 : 00 </td>
        </tr>
        <tr align="center" span style="font-size:18px">
            <td>2nd</td>
            <td>PM 22 : 00 ~ 23 : 00</td>
        </tr>
    </table>
</left>
*유동적으로 변경 될 수 있음<br><br>
- 의견충돌이 있을때 다수결의 의견을 따른다.(물론 소수의 의견도 최대한 수렴해본다.)

## Issue
- 아침회의 내용 정리( 각자 할일 등 )
- KPT 회고 
- 이슈 사항( error code 등 )

## Branch 이름 형식
- master
- dev
- feature

branch 이름 / 컴포넌트 이름<br>
( ex: feature / login )

## 변수 & 함수 이름 
- Camel-case<br>
( ex: 1. clientLogin<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. serverSignUp )<br>
*함수 이름: 동사형 

## Directory & File 이름
- Pascal-case<br>
( ex: 1. ClientSide<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. ServerSignOut)

## Node & npm 버전 통일 
- Node v14.17.5
- NPM v7.21.0

## lint- 
- beautify

## directory 구조

/
├── /hidden_track 
│   ├── client  
│   ├── README.md   
│   ├── /public                        # create-react-app이 만들어낸 파일로 yarn/npm start로 실행 시에 쓰입니다
│   └── /src                           # React 컴포넌트가 들어가는 폴더
│        ├── static                    # dummyData가 들어가는 폴더      
│        │    └── dummyData.js    
│        ├── App.css
│        ├── App.js                    # Twittler App이 작성되어 있습니다.
│        ├── index.js
├  package.json
└ .gitignore  
│   ├── server


  
