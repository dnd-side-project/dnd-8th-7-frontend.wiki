# Commit Convention
feat : 새로운 기능 추가 <br/>
fix : 버그 수정 <br/>
docs : 문서 수정 <br/>
style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우 <br/>
refactor : 코드 리펙토링 <br/>
test : 테스트 코드, 리펙토링 테스트 코드 추가 <br/>
chore : 빌드 업무 수정, 패키지 매니저 수정 

```
{type}: {message}(#{issue_num})
```

* type: 위에 있는 유형으로만
* message: 한글


# Branch Convention
main : 릴리즈 브랜치 <br/>
dev : 개발 브랜치(main 전 배포를 나가도 되는 문제 없는 브랜치)    
staging : 테스트 브랜치
- {type}/#{issue_num} : 이슈 브랜치
```
{type}/#{issue_num}
 ```

# PR Rules
1. 이슈 브랜치에서 작업 후 dev로 PR 요청
2. 1명 이상 approve 해야 PR 승인

# merge Rules
1. issue branch -> dev 시에는 PR로 fast forward merge
2. dev -> main 시에는 commit merge(배포 시 논의)





