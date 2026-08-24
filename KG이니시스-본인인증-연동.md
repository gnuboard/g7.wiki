# KG이니시스 본인인증 연동 방법 (그누보드7)

## 1. MID/API 키 설정
### 1) 사이트 우측 상단 관리자(프로필 클릭 > '관리자' 클릭)
<img width="594" height="545" alt="image" src="https://github.com/user-attachments/assets/bff89aae-8e3b-453c-ab00-a352b4ec3d5b" />

### 2) 좌측 사이드바 '플러그인' 클릭 > KG이니시스 본인인증 우측 점3개 클릭 > 설정 클릭
<img width="1015" height="755" alt="image" src="https://github.com/user-attachments/assets/8ce79567-2d84-4059-ba39-66b17f555345" />

### 3) 라이브 자격증명에 MID, API 키 입력
- **라이브 MID**: MID 입력
- **라이브 API 키**: API KEY 입력
<img width="1015" height="852" alt="image" src="https://github.com/user-attachments/assets/73e01b3d-9d0f-4934-a309-d7e308cc6743" />

**※ MID / API_KEY 띄어쓰기 없이 기입하여 주시기 바랍니다.**

## 2. 본인인증 프로바이더 적용
### 1) 좌측 사이드바 '환경설정' 클릭 > 본인인증 탭 > 프로바이더 섹션 > 인증 적용 목적별로 프로바이더를 'KG이니시스 본인확인'으로 부여
<img width="1122" height="852" alt="image" src="https://github.com/user-attachments/assets/1cddd3a5-1400-44c3-b0e1-726b8f2e031c" />

### 2) 환경설정 > 본인인증 > 정책 관리 > 본인인증을 사용하고자 하는 정책 활성화 여부 선택 
- **비밀번호 변경**: 정책키 'core.profile.password_change'를 활성화
- **회원가입시**: 정책키 'core.auth.signup_before_submit'를 활성화
- **회원탈퇴시**: 정책키 'core.account.withdraw'를 활성화
<img width="1250" height="843" alt="image" src="https://github.com/user-attachments/assets/5366360d-0d37-44e2-8174-d6a142e107ae" />

### 3) 이용하고자 하는 정책에 본인인증 적용 여부 확인 (회원가입 시)
<img width="1236" height="840" alt="image" src="https://github.com/user-attachments/assets/76b5ed52-f15b-4f3f-a33f-95f243016c1c" />
<img width="1282" height="839" alt="image" src="https://github.com/user-attachments/assets/ceb58de9-4fa8-4e0f-b2fe-a39b59fa3f3f" />

기술 연동 관련 문의는 SIR 문의게시판을 이용해주시기 바랍니다. ( https://sir.kr/co_qa )