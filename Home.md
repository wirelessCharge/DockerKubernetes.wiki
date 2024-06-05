curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

[도커공식 GPG키 추가]
echo \
> "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
> $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

[도커 설치]
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

systemctl status docker

[도커 명령어를 사용자 모드에서도 사용할 수 있도록 설정]
sudo usermod -aG docker $USER

[도커 동작 여부 테스트]
docker run hello-world

도커 웹 사이트
https://hub.docker.com/

도커이미지 다운로드
docker image pull {이미지 이름:태그 이름}

DIGEST 값을 이용한 이미지 다운로드
docker image pull [이미지 이름@DIGEST]