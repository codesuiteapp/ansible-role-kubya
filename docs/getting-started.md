# Kubya 개발 환경 설치와 첫 실행

## 1. 실습 환경 준비

Linux 또는 WSL Ubuntu의 Bash에서 Git과 Python 3.12, venv를 사용합니다. SSH로 접속할 일회용 Linux VM에는 Python 3와 sudo 권한이 필요합니다.

기존 키가 없는 일회용 VM을 사용합니다. 예제는 root의 SSH 설정 파일만 준비하며 키 값을 전달하지 않습니다. 전체 실행에는 외부 설치 스크립트와 저장소 접근이 포함됩니다.

```bash
mkdir -p ~/role-labs/kubya/roles
cd ~/role-labs/kubya
python3 -m venv .venv
source .venv/bin/activate
python -m pip install 'ansible==9.13.0' requests
git clone https://github.com/codesuiteapp/ansible-role-kubya.git roles/codesuiteapp.kubya
```

기존 작업 폴더를 쓰려면 위 복제 명령 대신 `ln -s /absolute/path/ansible-role-kubya roles/codesuiteapp.kubya`처럼 연결합니다. 아래 명령은 계속 실습 폴더에서 실행합니다.

## 2. 대상과 플레이북 지정

`inventory.ini`에 테스트 VM 한 대를 등록합니다. 문서용 주소와 SSH 사용자 이름을 바꾸세요.

```ini
[lab]
node1 ansible_host=192.0.2.10 ansible_user=ubuntu
```

`site.yml`에 다음 내용을 저장합니다.

```yaml
---
- name: Test ansible-role-kubya on an isolated host
  hosts: lab
  become: true
  vars:
    user_home: /root
    git_clone: false
    use_kube: false
  roles:
    - codesuiteapp.kubya
```

## 3. 대상 확인 후 적용

목록에 node1만 있고 ping 결과가 pong인지 확인합니다. 마지막 명령이 실제 VM을 변경합니다. sudo 암호가 필요하면 권한 상승 명령에 `-K`를 추가합니다.

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --list-hosts
ansible lab -i inventory.ini -m ansible.builtin.ping
ansible-playbook -i inventory.ini site.yml --limit node1 --tags ssh
```

## 4. 결과 확인

테스트 VM의 Bash에서 확인합니다.

```bash
sudo stat -c '%a %n' /root/.ssh /root/.ssh/config
```

현재 작업은 `.ssh`를 0755, config를 0600으로 설정합니다. 키 쌍을 생략하면 키 파일은 복사하지 않습니다. touch 작업으로 재실행 때 변경이 보고될 수 있습니다.

제어 머신에서 같은 적용 명령을 다시 실행해 `failed=0`과 `unreachable=0`을 확인합니다. 파일 내용 변경과 타임스탬프 변경을 구분하세요.

[README로 돌아가기](../README.md)
