## 작업자
1. master 에서 pull 진행
2. 본인의 이름 이니셜로 브랜치 생성 => 어차피 누가 한 건지 다 기록이 남기 때문에 구현한 기능으로 생성으로 바꾸면 어떨까요 ?
3. 작업 진행 후 commit, push 전에 master 에서 pull => pull 할 때 option 으로 --rebase 도 많이 붙이더라구요.
4. 본인 브랜치에 push (master 은 X)
5. PR 생성( master ← 본인 브랜치)
6. 작업 내용 작성 및 Reviewers 에 다른 팀원 추가
7. 슬랙에 PR 에 대한 메세지 남겨두기
8. Approve / comment 확인하여 merge & delete branch 진행

## 리뷰어
1. Pull Request 내 commit 을 하나씩 확인하며 코드 및 작업 내용 확인
2. Review Change 눌러서 comment (코드 내 조언이 있거나 작업 내용이 이해가 안갈 시) 또는 Approve 진행