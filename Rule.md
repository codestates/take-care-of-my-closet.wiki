# Team Rules

## PR 형식
[포지션] #PR number / commit message type : commit message<br>
( ex: [Client/server] #count /edit : Readme )

## Commit message
[commit message type] : simple commit message   
( ex: 1. fix : fix nav bar<br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. test : login server test )<br>
참고 : 1. https://beomseok95.tistory.com/328<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. https://hyeran-story.tistory.com/99

## Communication
- 의견충돌이 있을때 다수결의 의견을 따른다.(물론 소수의 의견도 최대한 수렴해본다.)

- 회의시간 
  <table style="border-collapse: collapse" border="1" bordercolor="#ccc" width="600" height="300" align="center">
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
  - 1st: 09:00 ~ 10:00
  - 중간점검: 17:30~18:00
  - 2nd: 22:00 ~ 23:00 <br>(유동적으로 변경 될 수 있음)

- 쉬는시간: 50분 마다 10분씩 휴식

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

## 변수이름 
- Camel-case<br>
( ex: 1. clientLogin<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. serverSignUp )<br>
*함수 이름: 동사형 

## 파일&생성자 이름 
- Pascal-case<br>
( ex: 1. ClientSide<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. ServerSignOut)

## Node & npm 버전 통일 
- Node v14.17.5
- NPM v7.21.0

## lint- 
- beautify


