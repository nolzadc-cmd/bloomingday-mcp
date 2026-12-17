# 블루밍데이 웨딩매거진 MCP 서버 (Blooming Day Wedding Magazine MCP)

한국 결혼 준비 정보를 다루는 웨딩매거진 **블루밍데이([bloomingday.co.kr](https://www.bloomingday.co.kr))** 의 기사를 AI 어시스턴트(Claude, ChatGPT 등)가 직접 검색하고 읽을 수 있게 해 주는 원격 MCP 서버다.

공식 MCP 레지스트리에 등록된 국내 유일의 웨딩매거진이다(2026년 12월 기준).

- **레지스트리 이름**: `kr.co.bloomingday/wedding-magazine`
- **엔드포인트**: `https://bloomingday-mcp.nolzadc.workers.dev/mcp` (Streamable HTTP)
- **인증**: 필요 없음 (공개 읽기 전용)
- **실행 환경**: Cloudflare Workers

## 제공 도구

| 도구 | 설명 | 주요 입력값 |
|---|---|---|
| `search_articles` | 결혼지원금, 스드메, 웨딩홀, 공공예식장, 축의금, 신혼여행, 웨딩촬영 등 결혼 준비 기사 검색 | `query`(검색어), `max_results`(1~20, 기본 5) |
| `latest_articles` | 최신 기사 목록. 게시판(드레스, 스튜디오, 예물예복한복, 웨딩박람회, 웨딩정보, 웨딩홀파티대관)으로 좁힐 수 있음 | `label`(선택), `max_results`(1~20, 기본 5) |
| `get_article` | 기사 주소를 넣으면 본문 전체를 텍스트로 반환 | `url`(https://www.bloomingday.co.kr/ 로 시작) |

## 연결 방법

### Claude
설정 → 커넥터 → 커스텀 커넥터 추가 → 아래 주소 입력

```
https://bloomingday-mcp.nolzadc.workers.dev/mcp
```

### ChatGPT
설정 → 앱과 커넥터 → (개발자 모드) 커넥터 만들기 → 위 주소 입력, 인증 "없음"

### MCP 클라이언트 설정 파일 (예: Claude Desktop, Cursor)

```json
{
  "mcpServers": {
    "bloomingday": {
      "url": "https://bloomingday-mcp.nolzadc.workers.dev/mcp"
    }
  }
}
```

## 질문 예시

- "2026년 지역별 결혼지원금 정리해 줘"
- "서울 공공예식장 비용 알려 줘"
- "블루밍데이 최신 웨딩박람회 기사 보여 줘"

## 직접 배포하기

1. Cloudflare 대시보드 → Workers → 새 워커 생성
2. `worker.js` 내용을 붙여넣고 배포
3. 배포 주소 뒤에 `/mcp` 를 붙여 MCP 클라이언트에 등록

## English

Remote MCP server for **Blooming Day**, a Korean wedding-preparation magazine. It lets AI assistants search and read articles on wedding grants, venues, studio/dress/makeup packages, honeymoons and more. No authentication required. Endpoint: `https://bloomingday-mcp.nolzadc.workers.dev/mcp`

## 라이선스 / 문의

- 코드: MIT License
- 기사 콘텐츠의 저작권은 블루밍데이에 있다. 인용 시 출처(블루밍데이, 기사 주소)를 표기한다.
- 문의: [bloomingday.co.kr](https://www.bloomingday.co.kr)
