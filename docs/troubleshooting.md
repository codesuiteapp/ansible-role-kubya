# Kubya 개발 환경 문제 해결

## 키가 생성되지 않음

`enc_id_rsa_key`와 `enc_id_rsa_pub`를 함께 제공하고 상위 디렉터리를 확인합니다.

## Vault 파일 생성 실패

태그 단독 실행 시 상위 `.ansible` 디렉터리와 경로가 먼저 준비돼 있어야 합니다.

## 패키지가 누락됨

패키지 설치 오류를 무시하는 작업이 있습니다. OS별 `kubya_packages`와 실제 실행 파일을 확인합니다.

[README로 돌아가기](../README.md)
