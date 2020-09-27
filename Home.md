index.jsp를 통해 실행하면 go to login page 와 go to register page 두가지 중 선택할수 있는 화면이 나옵니다.

먼저 go to register page를 통해 registerForm.jsp로 이동합니다. 

form태그를 통해 작성된 5가지 항목의 정보들을 register버튼을 눌러 DoRegister.java로 전송합니다.

DoRegister.java에서는 customer객체를 생성하고 5가지 항목 정보를 받아 customer객체 안에 모두 저장합니다.

그 뒤 service객체의 addCustomer함수로 customer정보를 customers Map에 저장합니다.

DoRegister.java에서 registerSuccess.jsp로 customer객체를 넘겨주며 이동합니다.

registerSuccess.jsp에서 이를 받아 5가지 정보들을 출력하고 회원가입 완료 메세지를 줍니다.

회원 등록이 되었다면 home으로 이동해 go to login page를 통해 로그인을 합니다.