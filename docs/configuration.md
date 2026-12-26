# Kubya 개발 환경 설정

[시작 가이드](getting-started.md)의 `site.yml`에서 `vars` 아래 값을 조정합니다.

| 변수 | 기본값 또는 입력 조건 | 동작 |
| --- | --- | --- |
| `user_home` | ~ | SSH·Kubernetes·Vault 파일 경로의 기준입니다. 일부 디렉터리는 ~ 경로를 직접 사용합니다. |
| `git_clone` / `use_kube` | true / true | Git 복제와 kubeconfig 준비를 각각 선택합니다. |
| `github_username` | codesuiteapp | ArchLinux의 Chezmoi 초기화에 사용합니다. |
| `local_ws` | ~/.local/workspace | 작업 폴더 자체만 0755로 맞춥니다. |
| `k9s_tail` | 10000 | 기존 K9s 설정의 tail 항목에 반영합니다. |
| `aval_pw_file` | ~/.ansible/.aval.pw | enc_aval_pw가 있을 때 root 소유 0600 파일을 만듭니다. |

[태그별 실행과 Vault](tags.md)에서 추가 설정을 확인합니다.

[기본 변수](../defaults/main.yml)

[README로 돌아가기](../README.md)
