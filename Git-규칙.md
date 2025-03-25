## 규칙
1. main, develop 브랜치로 push 금지
2. pull request 올린 뒤 머지하기 전에  approve 필요
3. commit 컨벤션 잘 지키기 (.gitmessage.txt 참고)  
commit 제목은 접두사 소문자로 시작  
i.e. feat: 본문 자세하게 쓰기  
4. pr 머지할때도 'merge: 내용' 이렇게 쓰기
5. 자주 확인하기

git status  
git log  
git branch  

### git commit 템플릿 지정
git config --local commit.template .gitmessage.txt

### 커밋하고 싶을때
git commit

### develop에 새로 merge된게 있을때
git fetch origin  
git rebase -i origin/develop  
pick 어쩌구 뜨면 :q  
git status  
충돌 있을 경우(both modified) 해결하고  
git add .  
git rebase --continue  
Successfully rebased and updated 이렇게 나올때까지 충돌 해결 + git add . + git rebase --continue 반복  

### push하고 싶을 때
git push origin [브랜치명]  
레포지토리에서 push한 브랜치로 갔을때 commits ahead of develop 확인하기 (behind랑 ahead of 같이 있으면 fetch, rebase 안한것임)  
push하고 develop으로 pull request 만들기  
develop <- feature/브랜치명  

### pr merge된 후
git switch develop  
git rebase -i origin/develop  
git branch -d [브랜치명]  # 기존 브랜치 삭제  
git switch -c [새 브랜치명]  