<html>
<body>
<!--StartFragment--><p>작성해주신 초안이 매우 구체적이고 좋습니다. 이를 바탕으로 실무에서 바로 사용할 수 있도록 **이벤트 명명 규칙을 통일(<code>resource:action</code>)**하고, **필요한 데이터 필드(payload)**를 보강하여 정리해 드립니다.</p>
<p>특히 <strong>기술 스택 선택/해제</strong>는 별도의 이벤트보다는 <code>widget:update</code>의 <code>content</code> 데이터를 변경하는 방식으로 처리하는 것이 확장성에 좋습니다.</p>
<hr>
<h1>웹 소켓</h1>
<h2>Workspace (접속, 상태, 커서)</h2>
<p><strong>핵심 변경 사항:</strong></p>
<ul>
<li><strong>Room 개념 도입:</strong> <code>projectId</code>는 매 요청마다 보내기보다, 처음에 <code>join</code> 할 때 방(Room) 개념으로 입장시키면 이후 페이로드를 줄일 수 있습니다.</li>
<li><strong>사용자 정보:</strong> 입장 시 <code>userId</code>뿐만 아니라, 다른 사람에게 보여줄 <code>nickname</code>, <code>color</code> 등의 정보도 함께 보내야 합니다.</li>
</ul>
<h3>프로젝트 입장/퇴장</h3>

이벤트명 | 방향 | 설명 | Payload 예시
-- | -- | -- | --
user:join | C → S | 특정 프로젝트 방 입장 (소켓 Room Join) | {"projectId": "pj-1", "user": {"id": "u1", "nickname": "James", "color": "#FF5733"}}
user:joined | S → C | (Broadcast) 다른 클라이언트에게 새 멤버 알림 | {"userId": "u1", "nickname": "James", "color": "#FF5733"}
user:leave | C → S | 프로젝트 방 퇴장 | {"projectId": "pj-1", "userId": "u1"}
user:left | S → C | (Broadcast) 멤버 퇴장 알림 | {"userId": "u1"}
user:status | S → C | 상태 변경 | {"status": "ONLINE"}


<!-- notionvc: 3a7f177a-4fca-40d1-8131-daa551165c6b --><!--EndFragment-->
</body>
</html>