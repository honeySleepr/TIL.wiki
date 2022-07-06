# Git

> [블로그](https://velog.io/@gruzzimo/Git)<br>
너무 한 글에 다 때려넣어서 보기가 더 힘든 것 같다. 쪼개야겠다.


### Git 파일 상태 분류

**Untracked** : Git의 관리 대상에 포함되지 않은 상태

**Unstaged** : Git의 관리 대상인 파일 중 변동이 생겼으나 add 되지 않은 상태

**Staged** : 변동 사항이 add 되어 저장된 상태. Commit 준비 완료

![](https://images.velog.io/images/gruzzimo/post/e0dfa628-b64b-4a36-b951-7424119c35df/image.png)

---
### add

untracked 또는 unstaged 상태인 파일을 staged 상태로 올린다

* `git add .`
git status 했을 때 표시되는 모든 파일을 add 한다
특정 파일 지정 시 "." 대신에 Main.java, *.txt(모든 txt파일) 등을 입력해주면 된다

* `git add -u`
untracked 파일은 add 되지 않도록 unstaged 상태인 파일만 add 시킨다 

### branch

* `git branch -d -r 원격저장소별칭/브랜치명`
ex) `git branch -d -r origin/develop-iOS`

fetch 잘못해서 git log 화면에 자꾸 뜨는 귀찮은 원격 저장소의 브랜치들을 untrack 시켜준다. (로컬에서만 안보이게 될뿐, 원격 저장소의 브랜치는 그대로 유지된다)
다시 보고싶으면 해당 브랜치를 fetch 해오면 된다.

### diff

* `git diff HEAD`
현재 HEAD가 위치한 커밋을 기준으로, 커밋 안된 파일들의 변동내역이 어떻게 되는지 확인 할 수 있다.

### log

* ` git log -p`
커밋 로그와 각 커밋의 변동 내역들을 같이 확인할 수 있다.
![](https://velog.velcdn.com/images/gruzzimo/post/314d2b27-c537-4c18-852d-87514aa56567/image.png)


### prune

* `git remote prune 원격저장소명`
원격 저장소에서는 삭제된 브랜치가 로컬에서는 여전히 보일 경우 해당 참조를 지워준다

### push

* `git push 원격저장소명 브랜치명`
원격 저장소의 브랜치를 로컬의 브랜치와 같도록 최신화 시킨다

* `git push 원격저장소명 -d 브랜치명`
원격 저장소의 브랜치 삭제 

### rebase

* `git rebase 브랜치1 브랜치2`
브랜치1 에다가 브랜치2를 rebase한다. 
(순서가 헷갈리지 않게 브랜치1->브랜치2 로 이어진다고 기억하였다)
브랜치 대신 커밋 해쉬값을 지정해도된다
현재 HEAD가 어느 브랜치에 있던 상관없이 사용 가능하다.

#### merge된 후 남아있는 브랜치를 없애는데도 쓸 수 있다
<details><summary>펼치기</summary>

![](https://media.vlpt.us/images/gruzzimo/post/f7fc7f44-039c-4d6a-9271-9e5c1ace809b/image.png)

이런 상태라고 했을 때 `git rebase test2 test1`을 하면

![](https://media.vlpt.us/images/gruzzimo/post/3f3611bd-f4b5-4818-9f95-782f3b6ac42c/image.png)

이렇게 한 줄로 정리된다. 순서는 달라졌지만 내용은 동일하다

* merge 시 충돌이 발생하는 상황에서는? 

`test1` 커밋과 `test1 + main` 커밋간에 충돌(conflict)이 나서 이를 해결한 뒤 merge 한 상태이다.

![](https://media.vlpt.us/images/gruzzimo/post/21fcb617-5a69-47da-8b6b-f16ca3a48b44/image.png)

여기서 위와 같은 방식으로 `rebase test2 test1`을 진행해보면 또 충돌이 난다. 기존에 충돌을 해결했던 **Merge커밋**을 지우고 `test1` 커밋과 `test1 + main` 커밋을 한줄로 이으려는 것이기 때문이다. 그래서 충돌을 다시 또 해결하면 다음과 같이 합쳐진다.

![](https://media.vlpt.us/images/gruzzimo/post/67bb15c7-84d2-46b2-9722-7b2650e53b5f/image.png)

여기서는 `test1 + main` 커밋으로 `test1` 커밋을 완전히 덮어버린 상태여서 `test1` 커밋이 사라지고 `test1 + main` 커밋만 남았다.
하지만 일방적인 덮어쓰기가 아닌 경우에는 `rebase test2 test1`을 할 경우 다음과 같이 새로운 커밋을 만들어 추가하게된다.

![](https://media.vlpt.us/images/gruzzimo/post/d2c6ee8e-3e7d-4aa6-babb-109b59c1b7cd/image.png) 
  ---
  
</details>
<br>

* `rebase -i 브랜치1 브랜치2` 
rebase와 같은 작업을 하면서 동시에 다음과 같은 여러 추가작업들을 할 수 있다.
	1. 여러 커밋을 한 커밋으로 합치기(squash)
    2. 여러 커밋 중 중간에 몇 커밋만 바꾸기(edit)
    3. 한 커밋을 여러개의 커밋으로 쪼개기(edit + reset + add + commit)
> rebase -i는 추후에 따로 정리해야할 것 같다.


### restore

* `git restore` 과 `git restore --staged`를 언제 쓸지는 git status 창에서 친절히 설명해준다 

### reset

* `git reset --hard HEAD~숫자` 또는 `git reset --hard 커밋id`
현재 HEAD 위치를 기준으로 입력된 숫자 만큼, 또는 지정 커밋까지 되돌아간다.
Ex : `git reset --hard HEAD~2` 하면 현재 HEAD에서 전, 전 커밋 상태로 되돌린다.

* --hard 있고 없고의 차이는, reset을 한 뒤에 변동 사항들을 다 날려버릴지, 아니면 작업내역(git status)에 놔둘지의 차이다.

Ex: **커밋 1**-> **커밋 2** 로 오면서 `one.txt`, `two.txt`가 추가되었는데, 커밋1으로 reset 한다고 하자. 

1. 그냥 reset만 하면 `git status` 했을 때 one.txt, two.txt가 남아있을 것고
2. --hard를 붙이면 `git status`에 아무것도 남지 않는다. 즉, 커밋1을 딱 commit 했을 때의 파일 상태로 돌아간다.

    * `git stash -u`
    * `git reset —hard HEAD`
    * `git log -p -1`
    * `git diff —staged`, `git diff HEAD`
    * `git clone —bare`
    * `git push —mirror`
    * `git push origin -d 브랜치명` : origin의 브랜치 삭제
    
### reflog

`git reflog`
모든 커밋 변동 사항들을 보여준다. 이를 이용해 reset으로 날려버린 커밋으로도 다시 되돌아갈 수 있다.
하지만 `reset --hard` 로 커밋이 안된 작업내역까지 날린 경우에는 해당 작업내역은 살릴 수 없다.

### stash
> 개꿀 기능. 현재 작업내역들을 다 임시로 저장해두고 status에서는 치워버린다. branch 바꿀거나 reset 할 때 사용하면 편하다

`git stash`
untracked를 제외한 모든 작업내역 파일들을 임시저장해두고 작업내역을 비운다

`git stash -u`
untracked까지 포함해서 stash 한다

`git stash -- 파일경로` 
해당 파일 또는 폴더만 stash 한다

> stash 저장 시 `-m "아무말"`을 붙이면 설명을 덧붙일 수 있다.
![](https://velog.velcdn.com/images/gruzzimo/post/ac7f873e-6046-4bd6-9121-5aecaf82ee23/image.png)

`git stash list`
stash 목록 확인. 
**stash@{번호}: ~내용~** 형태로 표기되는데, 아래에 소개되는 명령어들 뒤에 해당 번호를 추가하면 작업할 stash를 지정할 수 있다.
ex: `git stash pop 2` == stash@{2}를 pop 하겠다

`git stash apply`
가장 최근 stash를 꺼내지면 stash list에서 지우진 않는다

`git stash pop`
가장 최근 stash를 꺼내고 list에서 지운다

`git stash drop`
가장 최근 stash를 삭제한다

`git stash show -p`
가장 최근 stash의 변경내역을 보여준다

#### git log 했을 때 stash 내역 안보이게 하기
stash를 한 상태로 `git log --graph` 를 입력하면 아래와 같이 브랜치가 난잡해진다
![](https://velog.velcdn.com/images/gruzzimo/post/4adc13d6-6857-4510-83fe-e8d2de9ffe06/image.png)

* 이 경우 `git log --graph...` 명령어 뒤에 `--exclude=refs/stash`를 붙여주면 stash 로 인해 추가된 브랜치를 안보이도록 할 수 있다
  * 만약 `--all` 옵션도 포함시킬거라면, 위 명령 뒤에 `--all`이 오도록 해야한다.
  ex) `git log --graph --oneline --exclue=refs/stash --all`


### tag
> 커밋에 뭔가 표시를 남기고 싶을 때 사용한다

`git tag -a 태그명`
현재 HEAD 위치에 태그를 추가한다
커밋 메시지를 달 때와 똑같이 태그 메시지를 적는 vim 창이 표시된다

`git tag -d 태그명`
tag 삭제

`git show 태그명`
해당 태그에 대한 상세 정보를 보여준다

`git tag -n`
태그 리스트와 태그의 메시지를 표시한다 

`git checkout 태그명`
해당 태그 위치로 HEAD를 이동한다 

`git push 원격저장소이름 --tags` (ex: `git push origin —tags`)
원격 저장소로 로컬의 태그들을 전부 푸쉬한다 
`git push 원격저장소이름 tag 태그명`
태그 하나를 push 한다. “tag” 는 평소에 안붙여줘도 되지만, 혹시나 branch 이름과 태그 이름이 겹칠 경우 에러가 뜨기 때문에 명시해주자
	* tag는 커밋 간의 충돌을 일으키지 않는다. 즉, 예전 커밋에 태그를 달았다고 해도 그 커밋의 정보(해쉬값 등)는 바뀌지 않기 때문에, 다른 사람이 pull 받아도 충돌이 나지 않는다. 

`git pull` 도 push와 사용법은 같다.


* GitHub에서 태그 확인하기
![](https://velog.velcdn.com/images/gruzzimo/post/4ec84c55-55f9-401e-b4fe-999eaf1c5da1/image.png)



### Commit Template (커밋 템플릿)
커밋 시에 원하는 양식의 템플릿이 표시되도록 설정할 수 있다.

1. `.git` 파일이 있는 위치에 커밋 템플릿 양식을 적을 파일을 만든다.  txt든 md든 아무거나 상관없는 것 같다. 나는 `.gitcommit`으로 만들었다.
```
#### 기능 개발
#[#1]feat :sparkles::
#### 버그수정
#[#1]fix :bug::
#### 문서 작업
#[#1]docs :memo::
#### 테스트 코드 작성
#[#1]test :white_check_mark::
#### 리팩토링
#[#1]refact :recycle::
#### 간단한 수정
#[#1]chore :adhesive_bandage::

#### 본문 ####

```

2. 방금 만든 파일을 현재 프로젝트의 커밋 템플릿으로 설정한다 
`git l 파일명`

	* 여기서 `--local` 은 해당 프로젝트의 커밋에 적용한다는 뜻
	* `--global` 인 경우 해당 사용자 모든 커밋에 적용된다
	* `--system`  인 경우 해당 시스템의 모든 사용자의 커밋에 적용된다

3. 이제 git commit 을 해보면 vim 창에 해당 양식이 표기될 것이다
사용할 줄은 맨 앞의 주석(`#`) 표시를 지우면 된다.


### config --global

>git CLI의 설정들을 바꿀 수 있다.

`git config --global -l`
* global 설정들을 확인한다 (user.name, alias, 기본 에디터 등등)

`git config --global core.editor "vim"`
* git commit, rebase -i 등을 할 때 사용되는 에디터를 **vim**으로 바꾼다.


### alias
> 단축 명령어를 만들어 사용할 수 있다.
아래의 명령어를 이용할 수도 있고, **`~/.gitconfig` 에서 직접 할 수도 있다**

#### 등록
`git config --global alias.{단축명령어} "{수행 명령어}"`
* 예: `git config --global alias.c "commit"`을 등록해두면 
`git c` == `git commit`

#### 삭제
`git config --global --unset alias.{단축 명령어}`
* 단축명령어를 삭제한다


#### 등록된 alias 확인
`git config --get-regexp alias`
![](https://images.velog.io/images/gruzzimo/post/085f5858-af09-4b75-881e-66014a6a44a4/image.png)

📚**참고** 
https://goddaehee.tistory.com/273
https://johngrib.github.io/wiki/git-alias/
-`fzf` 라는 필터 프로그램? 같은걸 같이 사용해서 alias로 엄청 다양한 기능들을 만드셨다. 근데 아직 내가 이해할 수 있는 수준이 아닌듯하다

---
## zsh(터미널) 관련 단축키

`Ctrl + a` : 현재 줄의 맨 앞으로 커서 이동

`Ctrl + k` : 현재 커서 기준 뒤에 있는 문자 전부 삭제

`Ctrl + u` : 현재 줄의 문자 전부 삭제

`Ctrl + g` : 검색 모드에서 빠져나오기

`Ctrl + c` : 현재 프로세스 중단

📚**참고** 
http://www.geekmind.net/2011/01/shortcuts-to-improve-your-bash-zsh.html
