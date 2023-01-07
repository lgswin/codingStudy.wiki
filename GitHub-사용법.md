### 1. git 설치
https://git-scm.com/ <br>
-> 자신의 OS에 맞게 설치하면됨

### 2. git init 
-> 자신의 local storage 경로 지정

### 3. git add .  또는 git add file
-> push할 파일을 선택

### 4. git status (optional)
-> 선택된 파일 확인

### 5. git commit -m "messages"
-> 이렇게 추가된 파일들을 하나로 묶어 버저닝을 하는것

### 6. git remote add origin https://github.com/lgswin/codingStudy.git
-> github repository 와 연결

### 7. git remote -v (optional)
-> 현재 연결된 repository 확인

### 8. git push origin main
-> 지금까지 작업된 내용을 remote(서버)에 업로드(push)

## 여기까지에 아래와같은 에러가 난다면
```
$ git push origin main
To https://github.com/lgswin/codingStudy.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to 'https://github.com/lgswin/codingStudy.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. Integrate the remote changes (e.g.
hint: 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```
### 본인의 local branch가 master로 되어 있을수 있음.
```
git branch -m master main
git fetch origin
git branch -u origin/main main
git remote set-head origin -a
```

### 이래도 여전히 에러가 난다면
$ git pull origin main<br>
$ git push origin main

### 이래도 여전히 에러가 난다면
$ git push origin +main
