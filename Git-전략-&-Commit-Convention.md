![image](https://user-images.githubusercontent.com/55722186/156784045-7dbca95a-6e5f-4360-b264-9b63034982ad.png)

### Git 전략

- sub branch 이름은 대문자의 issue번호와 같습니다. `ISSUE-12` `ISSUE-19`
- 모든 머지는 PR이 필요합니다. (protection 걸을 예정)
  - 모든 PR은 최소 1명의 approve가 필요합니다. 
  - 가능하면 멘토+멘티 모두 approve받기를 권장합니다.

---

### Commit Convention

```text
// example
ISSUE-12 회원 가입 개발
ISSUE-19 스트리머 등록 개발
ISSUE-21 스트리머 해지 개발

README 수정
회원 가입 시퀀스 다이어그램 수정
```

- 제목에 issue를 prefix 작성합니다.
- 본문은 사용하지 않습니다.
- feature, refactor, chore 등의 prefix는 사용하지 않습니다.
    - 대부분 issue 단위로 작업되며, issue 조차 필요없을 정도로 작은 작업은 prefix 없이 commit 합니다.


