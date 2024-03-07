# 1. OS Install
1. JetPack 설치
https://developer.nvidia.com/embedded/jetpack

# 2. Environment
2-1. 리눅스 패키지 업데이트
sudo apt update

2-2. 리눅스 패키지 설치
sudo apt upgrade

2-3. 파이썬 설치 (python 3.x 은 자동지원되므로 생략)

# 3. Automatic Run upon Reboot
3-1. 실행 스크립트 파일 생성
nano /path/to/startup_script.sh

3-2. 실행 스크립트 내용 입력 (파이썬파일 저장한 경로로 수정 필요)
#!/bin/bash
cd /path/to/your/python/code
python3 socket_client.py

3-3. 재부팅시 실행되는 파일 위치하는 경로로 이동
nano ~/.bashrc

3-4. 재부팅시 실행되는 파일에 실행 스크립트 추가되도록 내용 수정
/path/to/startup_script.sh

