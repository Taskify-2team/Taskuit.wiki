## 상단 네비게이션바
<본인이 만든 대시보드인 경우>
![image](https://github.com/Taskify-2team/Taskuit/assets/99238479/2a18a77f-d029-414f-8151-a69fbe3fc8a8)
- 권한이 있는 대시보드의 경우, 왕관 아이콘이 표시되고 설정, 초대 버튼이 보입니다.


<본인이 만든 대시보드가 아닌 경우>
![image](https://github.com/Taskify-2team/Taskuit/assets/99238479/5918515d-eb3f-4eef-af3f-d137e9e7f0ba)
- 대시보드 타이틀에 왕관 아이콘이 숨김처리 됩니다.
- 설정, 초대 버튼이 숨김처리 됩니다.

<공통>
- 유저 프로필을 누르면 드롭 다운이 열립니다.
  - 내정보 ('/mypage')
  - 내 대쉬보드 ('/mydashboard')
  - 로그아웃 
- 현재 대시보드에 있는 맴버들의 프로필이 보이고, 인원수에 따라 2~3명 + 로 보입니다. (로그인 된 계정은 제외)
- 해당 프로필리스트 영역을 누르면, pagination으로 페이지별 5명의 인원을 출력하는 드롭다운이 보입니다. (로그인 된 계정 포함)
  
![image](https://github.com/Taskify-2team/Taskuit/assets/99238479/3523df7a-a8ad-4676-af84-658db29c0db1)

각 드롭다운은 ref를 사용하여 편의성 개선을 위해 외부 영역을 누르면 드롭다운이 닫히게 설계하였습니다.