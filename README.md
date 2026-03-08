# nobang-apps-public

NoBang Android 앱의 공개 자료 저장소입니다.
개인정보처리방침 등 외부 공개가 필요한 파일을 `nobang-apps`(private)에서 복사하여 관리합니다.

## 공개 URL

### 개인정보처리방침 (공통)
```
https://raw.githubusercontent.com/dogfootman/nobang-apps-public/main/common/privacy_policy.md
```

### 앱별
| 앱 | 경로 |
|----|------|
| 일심 (ilsim) | [apps/ilsim/](apps/ilsim/) |

## 관리 방법

`nobang-apps`(private)에서 수정 후 이 repo로 복사:
```bash
# 개인정보처리방침 업데이트 시
cp ../nobang-apps/common/privacy_policy.md ./common/privacy_policy.md
git add -A && git commit -m "sync: privacy_policy 업데이트" && git push
```

> ⚠️ 서명키, 민감 정보는 절대 이 repo에 포함하지 않습니다.
