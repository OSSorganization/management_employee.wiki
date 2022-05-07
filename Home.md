# 주제선정
- 직원 출퇴근 시스템
  * 출근시간과 퇴근시간 관리
  * 일한 시간으로 일급 계산(최저 시급)  

# 역할분담 
  * 김완(21900162)
    * 직원 한 명 출퇴근 시간 입력
    * 입력된 모든 직원들 출퇴근 시간 보여주기
    * 직원 한 명 출퇴근 시간 수정
    * 직원 한 명 출퇴근 파트 삭제
    * 지금까지의 내용 텍스트 파일에 저장
    * 저장된 텍스트 파일 내용 불러오기 
  
  * 김혜은(21900225)
    * 시간별 출근 시간 통계 보여주기(ex. 7시 타임에 누가 출근했는지)
    * 시간별 퇴근 시간 통계 보여주기(ex. 5시에 누가 퇴근했는지)
    * 해당 직원 출퇴근 시간 검색(A 직원의 출퇴근 시간이 언제인지 알려줌)
    * 해당 직원 일급 검색(A 직원 오늘 하루 일급은 얼마인지 알려줌)
    * main()함수 구현

# 함수 설명

* createEmployee  
  * 직원 정보 입력
  * 출근시간, 퇴근시간, 휴식시간 입력
  * 날짜입력 - '/'기준으로 월, 일 저장
  * 시간입력 - ':'기준으로 시간, 분 저장   
  <img width="412" alt="createEmployee" src="https://user-images.githubusercontent.com/103670794/167250567-d4e76057-bd97-447e-8edb-fd3b5b624ea7.PNG">
---           
* readEmployee, listEmployee 
  * 입력한 직원 정보 print
  * readEmployee함수는 해당 직원하나만 보여줌
  * listEmployee함수는 전체 직원을 보여줌
  <img width="526" alt="readEmployee" src="https://user-images.githubusercontent.com/103670794/167250799-2a2126a6-3f6b-4471-b03e-c97967b234ad.PNG">
  ---           
* void updateEmployee
  * 직원 정보 수정
  * listEmployee함수를 통해 직원을 보여주고 해당 번호 선택하고 수정
  * 수정   
  <img width="460" alt="before_updateEmployee" src="https://user-images.githubusercontent.com/103670794/167250836-50f2e884-3e2e-41cb-b031-46f27a1a6c11.PNG"> 
   
    * 수정 후  
  <img width="435" alt="after_updateEmployee" src="https://user-images.githubusercontent.com/103670794/167250890-77de315a-faef-446a-ae93-240c467a3e31.PNG">

* deleteEmployee
  * 해당 직원 정보 삭제
  * listEmployee함수를 통해 직원을 보여주고 해당 번호 선택하고 삭제
  * 삭제 전  
  <img width="395" alt="before_deleteEmployee" src="https://user-images.githubusercontent.com/103670794/167250956-5c5a7045-892b-40de-92a3-a46895062383.PNG">
   
  * 삭제 후   
  <img width="425" alt="after_deleteEmployee" src="https://user-images.githubusercontent.com/103670794/167250965-a64ce7dc-a62e-4ece-bf6d-bc5cfca589ee.PNG">  
* void saveData(Employee *a, int count)
  * 입력한 직원 정보 저장  
  <img width="258" alt="saveData" src="https://user-images.githubusercontent.com/103670794/167251079-e7c247ea-2554-45ba-9103-006e78f27625.PNG">
  
* int loadData(Employee *a);
  * 실행파일을 시작할 때 저장한 파일이 있으면 불러오기  
<img width="430" alt="loadData" src="https://user-images.githubusercontent.com/103670794/167251120-d9f46e9c-46e2-44d8-8153-28de2564e09b.PNG">


