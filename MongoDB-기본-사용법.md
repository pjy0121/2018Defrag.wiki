# MongoDB 기본 사용법
> 설치와 실행 부분은 Ubuntu 16.04 버전을 기준으로 작성하였음

## 1. 설치 및 실행
- #### 방법1. 압축파일 다운로드
    Step1. https://www.mongodb.com/download-center?jmp=nav#community 에 접속하여 Ubuntu 16.04 버전의 community-server를 다운로드한다.

    Step2. /data/db 폴더 생성 : 압축을 푼 뒤 home 디렉토리에서 data 폴더를 만들어주고 그 안에 db 폴더를 생성한다.(이 폴더에 앞으로 모든 데이터가 저장된다.)

    Step3. 서버 실행 : bin 폴더로 이동하여 서버인 mongod를 실행한다.
    Step4. 클라이언트 실행 : bin 폴더에서 클라이언트인 mongo를 실행한다.

따라서 터미널에서 다음 명령어들을 다음을 순차적으로 진행하면 된다.

    ```C
    cd /
    sudo mkdir data
    sudo mkdir data/db
    cd
    cd 압축 푼 폴더 경로/bin
    sudo ./mongod    # 서버 실행(sudo를 붙이지 않으면 접근 불가)
    ./mongo    # 클라이언트 실행
    ```

- #### 방법2. sudo 명령어로 다운로드
    Step1. 다운로드
    ```C
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2930ADAE8CAF5059EE73BB4B58712A2291FA4AD5
    echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.6 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.6.list
    sudo apt-get update
    sudo apt-get install -y mongodb-org
    ```
    
    Step 2. 실행
    ```C
    // 서버 실행/중단/재실행
    sudo service mongod start
    sudo service mongod stop
    sudo service mongod restart
    
    // 클라이언트 실행
    mongo
    ```
    - 실행이 되었다는 알림이 출력되지 않는다. 출력을 보려면 /var/log/mongodb/mongod.log 파일을 열면 됨
    - 데이터들은 /var/lib/mongodb 에 저장된다.
    - 방법1 처럼 /data/db를 만들어두면 터미널에서 mongod (서버) / mongo (클라이언트) 명령어만으로 클라이언트/서버 실행 가능 