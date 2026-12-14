# Hammerspoon 설정 검증

`AGENTS.md`가 정본이며 `CLAUDE.md`는 이 파일을 가리킨다. [실행·검증 메모](README.md#실행검증-메모)에 따라 저장소 루트에서 Lua 5.4 이상을 사용한다.

- `init.lua`는 설정 진입점이다. 창 배치 계산은 `sizeup/geometry.lua`, 알림은 `sizeup/feedback.lua`, 단축키 등록은 `sizeup/init.lua`에서 확인한다. 단축키를 바꾸면 [단축키 표](SHORTCUTS.md)와 중복 바인딩을 함께 확인한다.
- Lua 변경은 `lua -e "assert(loadfile('init.lua'))"`로 구문을 검사하고 `lua tests/geometry_spec.lua`와 `lua tests/feedback_spec.lua`를 각각 실행한다. 파일을 인자로 나열하면 첫 스크립트만 실행된다.
- 실제 단축키와 다중 모니터 동작은 Hammerspoon에서 확인한다. 사용자 환경에 설정을 다시 불러올 때는 적용 범위를 확인하고, 단위 테스트만 통과했다면 실사용 검증은 구분해 기록한다.
