\# 1주차 정리

git이란 : 파일의 변경 사항 추적하고 여러 사용자 간의 작업 조율을 위한 분산 버전 관리 시스템

왜쓰는가?  : 모든 사용자가 완전히 동일한 작업 내용을 공유할 수 있으니 원활한 협업이 가능



추적되는 파일의 세가지 상태 

> 변경 없음(unmodified): 변경되지 않은 파일을 의미

> 변경됨(modified): 변경된 파일을 의미

> 스테이지됨(staged): 선택적 파일 commit을 위한 준비 단계

modified된 파일 중 선택적으로 파일 stage 해서 커밋



작업은 local repository에 기록된다(commit을 통해 변경사항이 기록됨)

>  add, commit, push



.gitignore >  디렉토리 내에서 추적되지 않아야 하는 파일 목록을 지정해준다.



branch : 내 작업영역(독립적, 기능A)

> gir branch (name)로 생성 -> checkout, swich로 브랜치간 이동



merge > 현재 브랜치에서 다른 브랜치의 변경사항을 적용(충돌 위험있다, 협업의 경우 x)



pull requerst > 내 작업을 메인 브랜치에 반영(전체 기능)



