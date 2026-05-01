# Autoplies Desktop

Autoplies 데스크톱 애플리케이션의 **공식 릴리스**를 모아 두는 저장소입니다.  
빌드 산출물은 [GitHub Releases](https://github.com/Jungwoo-Ryu/autoplies-desktop/releases)에서 제공합니다.

## 다운로드

1. [Releases](https://github.com/Jungwoo-Ryu/autoplies-desktop/releases)로 이동합니다.
2. 최신 릴리스에서 사용 중인 OS에 맞는 설치 파일(또는 아카이브)을 받습니다.
3. 플랫폼별 설치 안내가 릴리스 노트에 있으면 그대로 따릅니다.

> macOS에서 “확인되지 않은 개발자” 경고가 나오면, 시스템 설정에서 해당 앱 실행을 허용하거나 공식 안내에 따라 처리하세요.

## 웹 다운로드 버튼과 연동

메인 프로젝트에서 데스크톱 설치 파일을 받도록 하려면 아래처럼 설정합니다.

1. 이 저장소 [Releases](https://github.com/Jungwoo-Ryu/autoplies-desktop/releases)에서 배포할 에셋을 고릅니다.
2. 해당 파일의 **직접 다운로드 URL**(GitHub가 제공하는 에셋용 HTTPS 링크)을 복사합니다.
3. 메인 프로젝트 **Admin → Desktop Activations → External download URL**에 그 HTTPS 링크를 넣습니다.

이후 `/api/desktop/releases/latest?...` 요청은 설정해 둔 주소로 **리다이렉트**되므로, 웹의 다운로드 버튼을 통해 사용자가 그 파일을 받게 됩니다. 새 버전을 올릴 때는 릴리스 에셋 URL이 바뀌면 Admin의 External download URL도 함께 갱신하세요.

## 버전

- 릴리스 태그와 [Releases](https://github.com/Jungwoo-Ryu/autoplies-desktop/releases)의 버전 번호가 배포 기준입니다.
- 변경 사항은 각 릴리스의 릴리스 노트를 참고하세요.

## 문제 제보

앱 동작 오류·설치 문제·보안 관련 문의는 이 저장소의 **Issues**로 남겨 주세요. 재현 절차, OS 버전, 사용 중인 설치 파일명(또는 릴리스 태그)을 함께 적어 주시면 대응에 도움이 됩니다.

## 라이선스

배포물에 포함된 라이선스 파일 또는 릴리스 노트의 안내를 따릅니다.
# autoplies-desktop
