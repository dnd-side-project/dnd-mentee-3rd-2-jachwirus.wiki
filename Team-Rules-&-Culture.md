# Ground Rule

1. 매주 수요일(온라인), 토요일(오프라인) 2회에 걸쳐 미팅을 진행합니다.
   미팅시간을 통해 현재까지 진행 과정, 힘든 점, 진행 방향에 대해 공유하고 같이 고민합니다.
2. 상대방 의견을 최대한 존중하며 반영합니다.
3. 모든 코드는 코드리뷰를 거친 후 merge 합니다.

# 일정 & 이슈 관리

프로젝트 현황을 [zenhub](https://github.com/dnd-mentee-3rd/dnd-mentee-3rd-2-jachwirus#workspaces)를 활용하여 공유합니다. <br>
각자 진행할 사항에 대해
1. 어떤 기능을 개발하는지
2. 해당 기능을 위해 필요한 세부적인 사항은 어떤 것이 있는지
3. 해당 기능이 왜 필요한지<br>
에 대해 이슈로 관리합니다.<br>
이슈 작성법은 기본적으로 사전에 작성된 [issue template](https://github.com/dnd-mentee-3rd/dnd-mentee-3rd-2-jachwirus/issues/new/choose)을 따릅니다.

# 브랜치 전략

우리는 Github Flow 를 활용합니다.
프로젝트의 규모가 크지 않은 점, 브랜치 구성을 간략하게 함으로써 관리의 용이성을 확보할 수 있는 점을 고려한 선택입니다.

# git conventions

1. 마스터에서는 commit 하지 않습니다.
2. 마스터에서 push 하지 않습니다.
3. 커밋 message는 **무엇**을 하는지 작성합니다.
   `feat`, `chore`, `fix` 등 prefix와 함께 영어로 작성합니다.
   > #### exameple 
   > `feat` : 새로운 기능 <br>
   > `fix` : 기능 수정 <br>
   > `refactor` : 리팩토링 <br>
   > `chore` : 잡다한 수정 <br>
   > 기타 사항 [참조](https://www.npmjs.com/package/@commitlint/cli) <br>

4. 커밋의 description은 **왜** 하는지에 대해 한글로 작성합니다.

이 모든 사항은 [husky](https://www.npmjs.com/package/husky)를 통해 강제적용됩니다.
해당 부분의 설정은 프로젝트의 루트 디렉토리에서 찾아볼 수 있습니다.

# code conventions

1. 함수명은 **동사** 로 작성합니다.
2. 변수명은 **명사** 로 작성합니다.
3. 모든 이름은 **camel case** 로 작성합니다.
