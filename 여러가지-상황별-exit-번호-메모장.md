https://wiki.kldp.org/HOWTO/html/Adv-Bash-Scr-HOWTO/exitcodes.html
1. 무한루프를 도는 프로세스를 실행하고 ctrl + c 입력하면 ^C 개행된다. 이후에  echo $?    -> 130
2. 무한루프를 도는 프로세스를 실행하고 ctrl + z 입력한뒤 ^Z 개행되고 zsh: suspended  ./a.out 개행됨. echo $?    -> 146
3. 무한루프를 도는 프로세스를 실행하고 ctrl + d 입력하면 ^d 개행 이 터미널에 표시되고 프로세스 멈춰지거나 그런건 없음.

4. 존재하지 않는 빌트인명령어가 배쉬파일 명령어 실행시킨뒤 에러메세지 출력됨. echo $? -> 127