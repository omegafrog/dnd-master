
## VictoriaLogs local

설정과 MCP 연결: [로컬 VictoriaLogs](../../docs/observability/victorialogs/README.md). 필요한 경우 `node .harness/scripts/harness-victorialogs.mjs start|check|stop --root <workspace_root>`를 직접 사용한다. start는 foreground이며 저장 데이터는 보존한다. 실제 사용자 경로 E2E에만 harness-exec profile을 사용한다. Spring Boot 개발 profile 연결은 설치된 `victorialogs-local-setup` 스킬이 기존 source/config에 맞춰 완료한다.

## Diagnostic log v1

[진단 로그 v1 계약](../../docs/observability/victorialogs/diagnostic-log-schema.md)을 따른다. 원본 JSONL은 기본 CLI `node .harness/scripts/harness-victorialogs.mjs validate-logs --root <workspace_root> --input <jsonl>`로 검사한다. Docker 없이 실행되며 실제 앱 emitter/context/redaction 및 수집 확인은 별도다.
