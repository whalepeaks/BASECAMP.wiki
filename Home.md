이 가이드를 반드시 따라야 할 필요는 없으나
여기서 설치된 Utility들은 전부 설치되어야 한다.

아래 나열된 모든 명령은 되도록 위에서부터 차례대로 실행될수 있도록 한다.

차례를 어기거나 명령을 잘못 입력하여 패키지가 꼬일 수 있고 
이런경우 WSL2를 제거하고 처음부터 다시 해야하는 불상사가 일어날 수 있다. 

그런 경우 가장 아래쪽 '클린설치를 위한 WSL, Ubuntu 삭제'를 참고하면 된다.

# WSL2 및 Ubuntu 설치

 # WSL2 설치                      
 1. Windows Update 확인 및 시행 
 2. 제어판 → Windows 기능 켜기/끄기 → ‘Linux용 Windows 하위 시스템’, ‘Windows 하이퍼바이저 플랫폼’ 체크
 3. 재부팅 → 시작 → PowerShell 검색 후 실행
 
 # 설치가능 패키지명 확인
 c:\> wsl --list --online    

 # 위에서 확인한 Ubuntu 설치.
 c:\> wsl --install -d <설치 패키지명>       // 설치중에 사용자ID 및 비밀번호 입력

 # 업데이트
 c:\> wsl --update

 # wsl2 실행 및 접속
 c:\> wsl                                   // 설치에 사용한 비밀번호가 기억나지 않는다면 wsl -u root 명령으로 root 접속할 수 있다.


# toolbox 개발환경 설치

 $ sudo apt update && upgrade

 # python3 설치
 $ sudo add-apt-repository ppa:deadsnakes/ppa

 # curl 설치
 $ sudo apt-get install curl      
 $ sudo apt-get update

 # python 3.7 설치
 $ sudo apt-get install -y python3.7

 # ubuntu에 내장된 이미 설치된 python3가 있을 수 있으므로 버전관리를 해주어야 한다. 기존 버전을 삭제하는것은 추천하지 않는다.
 # 설치되어있는 python3 목록 확인
 $ ls /usr/bin/python3*

 # update-alternatives로 python3 버전들을 등록한다. 
 # 여기서는 위에서 설치한 python3.7와 기존에 설치된 python3.10이 있다고 가정한다.
 $ sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.10 1     
 $ sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.7 2

 # python3 명령어로 실행될 버전을 선택한다.
 $ sudo update-alternatives --config python3

 # python3.7 정상 설치확인
 $ python3 --version
   Python 3.7.17

 # ModuleNotFoundError: No module named 'apt_pkg' 
 # 만약 위와 같은 오류가 난다면 다음 명령을 입력한다.
 $ sudo apt-get install python3-apt --reinstall
 $ cd /usr/lib/python3/dist-packages/
 $ sudo cp apt_pkg.cpython-310-x86_64-linux-gnu.so apt_pkg.so

 # python3.7-pip 설치(pip)
 $ sudo apt install python3.7-distutils
 $ cd /tmp
 $ curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
 $ python3.7 get-pip.py

 # pip 정상 설치 확인
 $ pip --version
  pip 24.0 from /home/bcmin/.local/lib/python3.7/site-packages/pip (python 3.7)

 # python alias (alias를 이용해도 된다) 
 $ apt install python-is-python3

 # nvm 설치
 $ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash

 # 터미널 재시작
 $ exit
 c:\> wsl --shutdown
 c:\> wsl

 # node 설치
 # 더 높은버전에서는 npm 패키지들이 제대로 설치되지 않으므로 별도의 수정이 없다면 반드시 해당 버전으로 설치한다.
 $ nvm install 14.19.3
 $ nvm alias default v14.19.3

 # ubuntu와 같이 설치된 docker 제거
 $ sudo apt-get remove docker docker-engine docker.io

 # docker설치전 사전 준비
 $ sudo apt-get install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common

 # apt key 추가
 $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

 # apt repository 추가
 $ sudo add-apt-repository \
    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
    $(lsb_release -cs) \
    stable"
 $ sudo apt-get update

 # Docker 설치
 $ sudo apt-get install -y docker-ce

 # docker service 시작.
 $ sudo service docker start

 # jq library 설치
 $ sudo apt install jq -y

 # docker-compose 설치
 $ VERSION=$(curl --silent https://api.github.com/repos/docker/compose/releases/latest | jq .name -r)
 $ DESTINATION=/usr/bin/docker-compose
 $ sudo curl -L https://github.com/docker/compose/releases/download/${VERSION}/docker-compose-$(uname -s)-$(uname -m) -o $DESTINATION
 $ sudo chmod 755 $DESTINATION

 # /usr/local/bin/docker-compose: line 1: Not: command not found
 # 위와 같은 오류가 발생한다면 /usr/local/bin/docker-compose 파일을 삭제한다.

 # virtualenv
 $ sudo apt install python3-virtualenv

 # 도커 user 추가
 sudo usermod -aG docker ${USER}

# splunk toolbox APP 빌드

 # git의 권한 획득후 소스코드를 본인의 개발 디렉토리에 내려받는다. 
 # 여기서는 /home/${USER}/workspace 를 개발 디렉토리로 하였다.
 $ mkdir /home/${USER}/workspace
 $ cd /home/${USER}/workspace
 $ git clone https://github.com/datawide/splunk-toolbox.git            // 접근 권한 키를 발급받아 입력해야 한다.

 # APP들을 빌드 한다. 버전 엉킴으로 인해 정상처리되지 않고 오류가 날 수 있다. 
 $ cd /home/${USER}/workspace/splunk-toolbox
 $ make app-build

 # 각 APP의 node module의 minor 버전을 업데이트 해준다.
 $ cd /home/${USER}/workspace/splunk-toolbox/toolbox_sms-src
 $ npm update
 $ cd /home/${USER}/workspace/splunk-toolbox/toolbox_report-src
 $ npm update
 $ cd /home/${USER}/workspace/splunk-toolbox/toolbox_board-src
 $ npm update

 # APP들을 다시 빌드한다. 여기서 정상적으로 처리되어야 한다.
 $ cd /home/${USER}/workspace/splunk-toolbox
 $ make app-build
 
# Splunk 설치 및 빌드된 APP 설치

 # Splunk 설치
 $ cd /tmp
 $ wget -O splunk-9.1.2-b6b9c8185839-Linux-x86_64.tgz "https://download.splunk.com/products/splunk/releases/9.1.2/linux/splunk-9.1.2-b6b9c8185839-Linux-x86_64.tgz"
 $ sudo tar -zxvf splunk-9.1.2-b6b9c8185839-Linux-x86_64.tgz -C /opt
 $ sudo chown -R ${USER}:${USER} /opt/splunk

 # Splunk Path 추가
 $ vi ~/.bashrc
   export SPLUNK_HOME=/opt/splunk
 $ vi ~/.bashrc

 # 최초실행.          // 여기서 라이선스 동의 및 신규 계정/비밀번호를 입력하고 기록해둔다.
 $ /opt/splunk/bin/splunk start

 # 설정, 기타 앱 복사
 $ cd ~/workspace/splunk-toolbox
 $ sudo cp -fR ./hack/splunk/etc ${SPLUNK_HOME}

 # mysql 설치 및 mysql connector를 위한 java 설정. TODO 뭔가 안됨... 추후에 수정
 # $ sudo cp -fR ./hack/mysql-connector-java-8.0.19.jar ${SPLUNK_HOME}/etc/
 # $ ./hack/connect_db_app_for_local.sh sms_test `hostname -I | awk '{print $1}'` 3306 mariadev
 # TODO connect_db_app_for_local.sh 에서 없는 경로인 /opt/splunk/etc/apps/splunk_app_db_connect 를 참조함

 # 앱 심볼릭 링크 생성
 $ ln -sfn ~/workspace/splunk-toolbox/toolbox_board/ ${SPLUNK_HOME}/etc/apps/
 $ ln -sfn ~/workspace/splunk-toolbox/toolbox_sms ${SPLUNK_HOME}/etc/apps/
 $ ln -sfn ~/workspace/splunk-toolbox/toolbox_report ${SPLUNK_HOME}/etc/apps/

 # 권한 정리
 $ sudo chown -h -R ${USER}:${USER} ${SPLUNK_HOME}

 # splunk 재시작
 $ ${SPLUNK_HOME}/bin/splunk restart

# 클린설치를 위한 WSL, Ubuntu 삭제

 # 
 1. 제어판 → 프로그램 추가/제거 → Ubuntu 삭제
 2. 제어판 → Windows 기능 켜기/끄기 → ‘Linux용 Windows 하위 시스템’ 체크 해제 // 이것을 하지않으면 옵션등의 값이 그대로 남아있기 때문에 번거롭지만 반드시 해야한다.
 3. 재부팅