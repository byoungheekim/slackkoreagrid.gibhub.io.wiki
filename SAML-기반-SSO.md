![image](https://github.com/user-attachments/assets/08917dcb-2d72-4d96-a400-9551b055348d)

Enterprise Grid 사용시 SAML 기반 SSO 연동은 필수 입니다. Grid 에서는 Multi IDP 연동을 지원합니다. (11개까지)

* 만약 Pro / Biz+ Plan 에서 Google Auth 를 사용하고 계셨던 경우에는 SAML 지원하는 SSO 로 변경이 필요합니다.

본 페이지에서는 Azure (Enter ID) / Okta / 구글 SAML SSO 에 대한 설정 가이드를 제공합니다.

## IDP 설정 방법
IDP 	설정 방법 (공식문서) 
구글	https://support.google.com/a/answer/6357481?hl=en
Okta	https://help.okta.com/en-us/content/topics/provisioning/slack/slck-integrate-slack.htm
Azure(Entra ID)	https://learn.microsoft.com/ko-kr/entra/identity/saas-apps/slack-tutorial
그외 지원 IDP : OneLogin, PingOne, PingFederate, Duo, LastPass, CyberArc, JumpCloud, Auth0, SecureAuth, MiniOrange, Shibboleth

Slack Help : https://slack.com/intl/ko-kr/help/articles/203772216-SAML-Single-Sign-On

## 필요 권한
조직 소유자 이상

아래 Tutorial 은 참고 자료로만 사용하여 주십시요. (설정전 IDP 벤더와 더블 체크 필수)

Azure AD(Entra ID) Tutorial
Entra ID 설정 상세
Okta Tutorial
Okta 설정 상세
Google SAML SSO Tutorial
Google SAML 설정 상세
https://bookstack.byounghee.synology.me:6876/link/2#bkmrk--7
 
