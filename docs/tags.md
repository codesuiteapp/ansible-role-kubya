# 태그별 실행과 Vault

## 원하는 작업만 실행

[실습](getting-started.md)에서 만든 인벤토리와 플레이북을 사용합니다. 전체 실행에는 태그 없는 작업이 포함됩니다.

```bash
ansible-playbook -i inventory.ini site.yml --list-tags
ansible-playbook -i inventory.ini site.yml --list-tasks --tags kube
```

| 태그 | 동작과 주의점 |
| --- | --- |
| `pkg` | 패키지 캐시를 갱신하고 pacman 이외 환경에서 `kubya_packages`를 설치합니다. |
| `ssh` | 디렉터리와 config를 준비하고 두 키 변수가 있으면 키를 복사합니다. |
| `kube` | `use_kube: true`일 때만 디렉터리와 0400 설정 파일을 준비합니다. 인증 내용은 별도로 공급합니다. |
| `k9s` | 기존 `k9s_config` 파일이 있을 때 tail 값을 조정합니다. |
| `git_clone`, `sync` | 같은 복제 작업을 선택합니다. `git_clone: true`와 `enc_gh_user`, `enc_gh_token`이 필요합니다. |
| `vault_password` | `enc_aval_pw`가 있으면 `aval_pw_file`을 root 소유로 작성합니다. |

## 암호화된 입력 전달

1. 격리된 VM에서 대상 키와 설정 파일을 먼저 백업합니다. 기본 경로는 root로 실행하면 `/root` 기준입니다. `user_home`을 바꿔도 일부 디렉터리 생성 작업은 `~`를 직접 사용합니다.
2. `ansible-vault create secrets.yml`을 실행하고 필요한 변수만 저장합니다. SSH는 `enc_id_rsa_key`와 `enc_id_rsa_pub`가 모두 필요합니다. 개인키의 줄바꿈을 유지합니다.
3. 원본 키와 Vault 암호 파일을 Git에 추가하지 마세요. `vault_password` 태그만 실행할 때는 해당 상위 디렉터리가 먼저 존재해야 합니다.

```bash
ansible-playbook -i inventory.ini site.yml --limit node1 --tags ssh -e @secrets.yml --ask-vault-pass
```

## 전체 실행 전 확인

Git 작업은 대상 저장소의 dev 브랜치를 강제로 갱신할 수 있습니다. 기존 작업 폴더를 보존하고 새 경로를 사용하세요. 인증 정보가 포함된 URL이 Git 설정에 남을 수 있으므로 로그와 원격 URL을 공유하지 않습니다. 전체 실행은 Chezmoi 설치 또는 초기화, Debian 계열의 심볼릭 링크 설정도 포함합니다. 실행할 외부 스크립트의 출처와 변경 범위를 먼저 검토합니다.

[README로 돌아가기](../README.md)
