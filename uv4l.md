### device check

// 펌웨어 업데이트하기
$ sudo rpi-update

// 웹캠이 인식됐는지 확인하기 
$ v4l2-ctl -V (했는데 허가 안됨 이런식으로 나온다면 terminal에서 raspi-config -> interfacing option - camera - enable)

// uv4l로 웹캠화면 한번 찍기
$ dd if=/dev/video0 of=snapshot.jpeg bs=11M count=1

### uv4l install

참고사이트 
https://blog.naver.com/rhrkdfus/221405053557
아래의 내용은 해당 사이트를 참조하여 작성하였음 (추가 : https://www.linux-projects.org/uv4l/installation)

1. curl http://www.linux-projects.org/listing/uv4l_repo/lpkey.asc | sudo apt-key add -
2. sudo nano /etc/apt/sources.list 에서 버전에 맞춰 아래에 deb http://www.linux-projects.org/listing/uv4l_repo/raspbian/stretch stretch main 
3. sudo apt-get update

uv4l install<br>
4.  sudo apt-get install uv4l uv4l-raspicam<br>
5. sudo apt-get install uv4l-raspicam-extras (부팅 패키지 설치)<br>
6. sudo apt-get install uv4l-server uv4l-uvc uv4l-xscreen uv4l-mjpegstream uv4l-dummy uv4l-raspidisp (스트리밍 서버를 위한 패키지 설치)<br>
7. http://192.168.137.28:8080 에 들어가서 확인해보면 됨

* sudo apt-get install uv4l-webrtc (webRTC 설치)

// 시작
$ sudo service uv4l_raspicam restart

// 원하는 옵션으로 시작
$ uv4l —driver raspicam —auto-video_nr —width 640 —height 480 —encoding jpeg   

// 강제종료
$ sudo pkill uv4l  