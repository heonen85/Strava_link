# Slack 태스크를 Notion으로 동기화

#notion_link 채널의 어제 메시지를 스캔해서 중요한 것만 Notion으로 동기화합니다.

## 작업 단계

1. **Slack에서 어제 메시지 가져오기**
   - 채널: #notion_link (ID: C09V5JHLHN1)
   - 기간: 어제 (00:00 - 23:59)
   - Slack API 사용: conversations.history

2. **중요한 메시지 필터링**
   - 포함 조건:
     - 리액션 5개 이상
     - 긴급 키워드 포함: "urgent", "긴급", "asap", "장애"
     - @channel 또는 @here 멘션 포함
   - 제외 조건:
     - ✅ 리액션 있음 (이미 처리됨)

3. **메시지 자동 분류**
   - **Priority (우선순위):**
     - High: "urgent", "긴급", "asap", "장애" 포함
     - Medium: "중요", "important", "필요", "need" 포함
     - Low: 나머지
   - **Category (카테고리):**
     - 🐛 Bug: "bug", "버그", "에러", "error", "오류", "장애" 포함
     - ✨ Feature: "feature", "기능", "추가", "new" 포함
     - 🔧 Improvement: 나머지

4. **Notion에 태스크 생성**
   - Database URL: https://www.notion.so/heonen85/e10be2e76975466588b4d8dc3803d894
   - Data Source: collection://56ad7697-a806-436f-8235-31979c934822
   - 필터링된 각 메시지마다:
     - Name: 메시지 요약 (최대 50자)
     - Category: 자동 감지된 카테고리
     - Priority: 자동 감지된 우선순위
     - Status: "New"
     - Source Channel: "#notion_link"
     - Source URL: Slack 메시지 퍼머링크

5. **Slack 메시지 업데이트**
   - 처리된 각 메시지에 ✅ 리액션 추가
   - 스레드에 Notion 페이지 링크 답글 작성

6. **#notion_link에 요약 보고서 전송**
   - 우선순위별 개수 (High/Medium/Low)
   - 카테고리별 개수 (Bug/Feature/Improvement)
   - 생성된 태스크 목록 (Notion 링크 포함)
   - Notion 데이터베이스 링크

## 환경 변수
- Slack Token: $SLACK_TOKEN (환경변수에서 가져오기)
- Channel ID: C09V5JHLHN1
- Notion Database: e10be2e76975466588b4d8dc3803d894
- Notion Data Source: collection://56ad7697-a806-436f-8235-31979c934822

## 구현 방법

다음 도구들을 사용:
- Bash + curl: Slack API 호출
- mcp__notion__notion-create-pages: Notion 태스크 생성
- mcp__notion__notion-search: 생성 확인
