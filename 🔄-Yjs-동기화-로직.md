<html><head></head><body><h1>🧠 Yjs 실시간 동기화 아키텍처 (Yjs + Hocuspocus + Zustand)</h1><blockquote><p>목표: 실시간 협업에서 데이터 일관성(Conflict-free)을 보장하면서, React 렌더링 비용을 최소화하기 위해<br><strong>Yjs(Doc) → Zustand(Store) → React(UI)</strong> 단방향 데이터 흐름을 채택합니다.<br>Yjs는 <strong>Source of Truth</strong>, Zustand는 <strong>UI 최적화용 Client State Cache</strong> 역할을 수행합니다.</p></blockquote><hr><h2>1. 개요 (Overview)</h2><p>본 프로젝트는 다음 조합으로 실시간 협업을 구현합니다.</p><ul><li><p><strong>Yjs (CRDT)</strong></p><ul><li><p>클라이언트 간 동시 편집에서도 충돌 없이 병합되는 데이터 구조 제공</p></li><li><p>Doc 단위로 상태를 영구 동기화할 수 있는 기반 (Widgets, Order, Content 등)</p></li></ul></li><li><p><strong>Hocuspocus (WebSocket Provider)</strong></p><ul><li><p>Yjs 업데이트를 WebSocket으로 브로드캐스트/수신</p></li><li><p>연결/재연결/동기화 흐름을 Provider가 담당</p></li><li><p><strong>Awareness</strong>로 “임시 상태(커서, 드래그/리사이즈)” 공유</p></li></ul></li><li><p><strong>Zustand (Client Store)</strong></p><ul><li><p>Yjs의 변경을 관찰(Observer)해서 <strong>UI 렌더링에 적합한 형태(JSON 객체)</strong> 로 변환/캐싱</p></li><li><p><strong>참조 안정성(reference stability)</strong> 을 유지해 React 컴포넌트의 불필요한 리렌더링을 억제</p></li></ul></li></ul><hr><h2>2. 데이터 구조 (Data Model)</h2><h3>2.1 Root 구조</h3><p>Y.Doc의 Root는 “위젯 데이터”와 “위젯 순서”로 구성됩니다.</p>
Key | Type | 설명
-- | -- | --
widgets | Y.Map<WidgetData> | 모든 위젯 데이터 저장 Map (Key: widgetId)
widgetOrder | Y.Array<string> | 위젯 렌더 순서(레이어)를 관리하는 ID 배열

<h3 data-start="1394" data-end="1431">2.2 Widget Data 구조 (<code data-start="1418" data-end="1430">WidgetData</code>)</h3>
<p data-start="1433" data-end="1468">각 위젯은 공통 레이아웃 + 위젯별 커스텀 콘텐츠로 구성됩니다.</p>
<pre class="overflow-visible! px-0!" data-start="1470" data-end="1848"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ts"><span><span><span class="hljs-keyword">interface</span></span><span> </span><span><span class="hljs-title class_">WidgetData</span></span><span> {
  </span><span><span class="hljs-attr">widgetId</span></span><span>: </span><span><span class="hljs-built_in">string</span></span><span>;
  </span><span><span class="hljs-attr">type</span></span><span>: </span><span><span class="hljs-title class_">WidgetType</span></span><span>;       </span><span><span class="hljs-comment">// 예: 'TECH_STACK', 'COLLABORATION'</span></span><span>
  </span><span><span class="hljs-attr">createdAt</span></span><span>: </span><span><span class="hljs-built_in">number</span></span><span>;      </span><span><span class="hljs-comment">// unix ms</span></span><span>

  </span><span><span class="hljs-attr">layout</span></span><span>: {
    </span><span><span class="hljs-attr">x</span></span><span>: </span><span><span class="hljs-built_in">number</span></span><span>;
    </span><span><span class="hljs-attr">y</span></span><span>: </span><span><span class="hljs-built_in">number</span></span><span>;
    </span><span><span class="hljs-attr">width</span></span><span>?: </span><span><span class="hljs-built_in">number</span></span><span>;
    </span><span><span class="hljs-attr">height</span></span><span>?: </span><span><span class="hljs-built_in">number</span></span><span>;

    </span><span><span class="hljs-comment">// 영구 저장이 아니라, widgetOrder 인덱스로 동적 계산하는 값(권장)</span></span><span>
    </span><span><span class="hljs-attr">zIndex</span></span><span>: </span><span><span class="hljs-built_in">number</span></span><span>;
  };

  </span><span><span class="hljs-comment">// 위젯별 커스텀 데이터 (실제 Yjs에서는 Y.Map 구조)</span></span><span>
  </span><span><span class="hljs-attr">content</span></span><span>: </span><span><span class="hljs-title class_">WidgetContent</span></span><span>;
}
</span></span></code></div></div></pre>
<h4 data-start="1850" data-end="1865">레이어 규칙(권장)</h4>
<ul data-start="1866" data-end="2018">
<li data-start="1866" data-end="1905">
<p data-start="1868" data-end="1905"><code data-start="1868" data-end="1881">widgetOrder</code>의 <strong data-start="1883" data-end="1898">뒤에 있을수록 더 위</strong>(front)</p>
</li>
<li data-start="1906" data-end="1967">
<p data-start="1908" data-end="1967"><code data-start="1908" data-end="1948">zIndex = widgetOrder.indexOf(widgetId)</code> 또는 반대로 팀 규칙에 맞게 통일</p>
</li>
<li data-start="1968" data-end="2018">
<p data-start="1970" data-end="2018">“맨 앞으로 가져오기”는 <code data-start="1984" data-end="1997">widgetOrder</code>에서 해당 id를 <strong data-start="2007" data-end="2018">맨 뒤로 이동</strong></p>
</li>
</ul>
<hr data-start="2020" data-end="2023">
<h2 data-start="2025" data-end="2062">3. 동기화 메커니즘 (Synchronization Flow)</h2>
<h3 data-start="2064" data-end="2080">3.1 전체 흐름 요약</h3>
<p data-start="2082" data-end="2128">본 시스템은 <strong data-start="2089" data-end="2114">Yjs → Zustand → React</strong> 단방향 흐름을 따릅니다.</p>
<ol data-start="2130" data-end="2624">
<li data-start="2130" data-end="2240">
<p data-start="2133" data-end="2151"><strong data-start="2133" data-end="2149">Observe (관찰)</strong></p>
<ul data-start="2155" data-end="2240">
<li data-start="2155" data-end="2209">
<p data-start="2157" data-end="2209"><code data-start="2157" data-end="2166">widgets</code>(Map), <code data-start="2173" data-end="2186">widgetOrder</code>(Array)에 Observer를 등록</p>
</li>
<li data-start="2213" data-end="2240">
<p data-start="2215" data-end="2240">(예: <code data-start="2219" data-end="2228">sync.ts</code>) 변경 이벤트를 수신</p>
</li>
</ul>
</li>
<li data-start="2242" data-end="2398">
<p data-start="2245" data-end="2265"><strong data-start="2245" data-end="2263">Transform (변환)</strong></p>
<ul data-start="2269" data-end="2398">
<li data-start="2269" data-end="2333">
<p data-start="2271" data-end="2333">Yjs 내부 타입(<code data-start="2281" data-end="2288">Y.Map</code>, <code data-start="2290" data-end="2299">Y.Array</code>, <code data-start="2301" data-end="2309">Y.Text</code>)은 React에서 바로 쓰기 불편하므로</p>
</li>
<li data-start="2337" data-end="2398">
<p data-start="2339" data-end="2398"><code data-start="2339" data-end="2360">yWidgetToWidgetData</code> 같은 유틸로 <strong data-start="2368" data-end="2393">Plain JS Object(JSON)</strong> 로 변환</p>
</li>
</ul>
</li>
<li data-start="2400" data-end="2509">
<p data-start="2403" data-end="2420"><strong data-start="2403" data-end="2418">Update (갱신)</strong></p>
<ul data-start="2424" data-end="2509">
<li data-start="2424" data-end="2474">
<p data-start="2426" data-end="2474">변환된 결과를 <code data-start="2434" data-end="2459">useWorkspaceWidgetStore</code>(Zustand)에 반영</p>
</li>
<li data-start="2478" data-end="2509">
<p data-start="2480" data-end="2509">Store 업데이트가 React 렌더링의 트리거가 됨</p>
</li>
</ul>
</li>
<li data-start="2511" data-end="2624">
<p data-start="2514" data-end="2538"><strong data-start="2514" data-end="2536">Optimization (최적화)</strong></p>
<ul data-start="2542" data-end="2624">
<li data-start="2542" data-end="2593">
<p data-start="2544" data-end="2593"><code data-start="2544" data-end="2563">isWidgetDataEqual</code>로 변경이 없는 위젯은 <strong data-start="2576" data-end="2591">기존 객체 참조 유지</strong></p>
</li>
<li data-start="2597" data-end="2624">
<p data-start="2599" data-end="2624">결과적으로 “바뀐 위젯만” 리렌더링되도록 유도</p>
</li>
</ul>
</li>
</ol>
<hr data-start="2626" data-end="2629">
<h3 data-start="2631" data-end="2664">3.2 왜 Yjs → Zustand 캐시가 필요한가?</h3>
<ul data-start="2666" data-end="2752">
<li data-start="2666" data-end="2701">
<p data-start="2668" data-end="2701">Yjs는 CRDT로서 <strong data-start="2680" data-end="2690">동기화/병합</strong>에는 최적이지만,</p>
</li>
<li data-start="2702" data-end="2752">
<p data-start="2704" data-end="2752">React UI는 <strong data-start="2714" data-end="2741">selector 기반 구독 + 참조 안정성</strong>이 매우 중요합니다.</p>
</li>
</ul>
<p data-start="2754" data-end="2758">따라서:</p>
<ul data-start="2759" data-end="2825">
<li data-start="2759" data-end="2774">
<p data-start="2761" data-end="2774">Yjs는 “정확한 원본”</p>
</li>
<li data-start="2775" data-end="2825">
<p data-start="2777" data-end="2825">Zustand는 “렌더링 최적화를 위한 읽기 모델(read model)”로 동작합니다.</p>
</li>
</ul>
<hr data-start="2827" data-end="2830">
<h3 data-start="2832" data-end="2854">3.3 Observe 설계 포인트</h3>
<ul data-start="2856" data-end="3040">
<li data-start="2856" data-end="2952">
<p data-start="2858" data-end="2864">관찰 대상:</p>
<ul data-start="2867" data-end="2952">
<li data-start="2867" data-end="2921">
<p data-start="2869" data-end="2921"><code data-start="2869" data-end="2891">widgets.observe(...)</code> 또는 <code data-start="2895" data-end="2921">widgets.observeDeep(...)</code></p>
</li>
<li data-start="2924" data-end="2952">
<p data-start="2926" data-end="2952"><code data-start="2926" data-end="2952">widgetOrder.observe(...)</code></p>
</li>
</ul>
</li>
<li data-start="2953" data-end="3040">
<p data-start="2955" data-end="3040">이벤트 단위가 너무 세밀하면 렌더링이 과도해질 수 있으므로,<br data-start="2988" data-end="2991">
“필요한 범위만 observeDeep”하거나 “변환을 최소화”하는 전략을 사용합니다.</p>
</li>
</ul>
<hr data-start="3042" data-end="3045">
<h3 data-start="3047" data-end="3071">3.4 Transform 설계 포인트</h3>
<ul data-start="3073" data-end="3192">
<li data-start="3073" data-end="3094">
<p data-start="3075" data-end="3094"><code data-start="3075" data-end="3082">Y.Map</code> → <code data-start="3085" data-end="3094">{ ... }</code></p>
</li>
<li data-start="3095" data-end="3118">
<p data-start="3097" data-end="3118"><code data-start="3097" data-end="3106">Y.Array</code> → <code data-start="3109" data-end="3118">[ ... ]</code></p>
</li>
<li data-start="3119" data-end="3149">
<p data-start="3121" data-end="3149"><code data-start="3121" data-end="3129">Y.Text</code> → <code data-start="3132" data-end="3140">string</code> (UI 출력용)</p>
</li>
<li data-start="3150" data-end="3192">
<p data-start="3152" data-end="3192"><strong data-start="3152" data-end="3167">레이어(zIndex)</strong> 는 <code data-start="3170" data-end="3183">widgetOrder</code>를 기준으로 계산</p>
</li>
</ul>
<blockquote data-start="3194" data-end="3262">
<p data-start="3196" data-end="3262"><code data-start="3196" data-end="3217">yWidgetToWidgetData</code>는 “Yjs 내부 구조를 UI 친화적인 객체로 만드는 표준 변환기”로 취급합니다.</p>
</blockquote>
<hr data-start="3264" data-end="3267">
<h3 data-start="3269" data-end="3296">3.5 Update + 최적화 설계 포인트</h3>
<ul data-start="3298" data-end="3366">
<li data-start="3298" data-end="3366">
<p data-start="3300" data-end="3316">Store 반영 시 위젯별로:</p>
<ul data-start="3319" data-end="3366">
<li data-start="3319" data-end="3336">
<p data-start="3321" data-end="3336">변경된 위젯만 새 객체 생성</p>
</li>
<li data-start="3339" data-end="3366">
<p data-start="3341" data-end="3366">변경되지 않은 위젯은 이전 참조를 그대로 유지</p>
</li>
</ul>
</li>
</ul>
<p data-start="3368" data-end="3392"><code data-start="3368" data-end="3387">isWidgetDataEqual</code>의 역할:</p>
<ul data-start="3393" data-end="3459">
<li data-start="3393" data-end="3424">
<p data-start="3395" data-end="3424">의미 있는 변경인지 판별하여 <strong data-start="3411" data-end="3424">렌더링 폭발 방지</strong></p>
</li>
<li data-start="3425" data-end="3459">
<p data-start="3427" data-end="3459">드래그/리사이즈처럼 초당 이벤트가 많은 작업에서 효과가 큼</p>
</li>
</ul>
<hr data-start="3461" data-end="3464">
<h2 data-start="3466" data-end="3488">4. 데이터 조작 (Actions)</h2>
<h3 data-start="3490" data-end="3500">4.1 원칙</h3>
<p data-start="3502" data-end="3520">UI 이벤트로 인한 모든 변경은:</p>
<ul data-start="3521" data-end="3623">
<li data-start="3521" data-end="3546">
<p data-start="3523" data-end="3546"><strong data-start="3523" data-end="3546">Zustand를 직접 수정하지 않고</strong></p>
</li>
<li data-start="3547" data-end="3573">
<p data-start="3549" data-end="3573">반드시 <strong data-start="3553" data-end="3567">Yjs Action</strong>을 호출하여</p>
</li>
<li data-start="3574" data-end="3623">
<p data-start="3576" data-end="3623"><code data-start="3576" data-end="3605">doc.transact(() =&gt; { ... })</code> 내부에서 원자적으로 처리합니다.</p>
</li>
</ul>
<blockquote data-start="3625" data-end="3695">
<p data-start="3627" data-end="3695">UI는 “명령(Action)을 Yjs에 요청”하고,<br data-start="3655" data-end="3658">
반영은 “Observer를 통해 Store/UI로 전달”됩니다.</p>
</blockquote>
<hr data-start="3697" data-end="3700">
<h3 data-start="3702" data-end="3726">4.2 위젯 프레임(Frame) 액션</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
액션 | 함수 | 동작
-- | -- | --
생성 | createWidgetAction | widgets.set(widgetId, ...) + widgetOrder.push([widgetId])
삭제 | deleteWidgetAction | widgets.delete(widgetId) + widgetOrder에서 id 제거
이동/리사이즈 | updateWidgetLayoutAction | layout.x/y/width/height만 부분 업데이트
맨 앞으로 | bringToFrontAction | widgetOrder에서 id를 맨 뒤로 이동

</div></div>

<hr><h3>4.3 위젯 콘텐츠(Content) 액션</h3><p>콘텐츠 구조는 위젯마다 다르므로, 내부 수정은 <strong>경로 매핑 기반 추상화</strong>를 사용합니다.</p><h4>경로 매핑: <code inline="">WIDGET_PATH_MAP</code></h4><ul><li><p>UI 필드 Key와 실제 Yjs 저장 경로(Path)를 매핑</p></li><li><p>예: <code inline="">GIT_CONVENTION.useGitmoji</code> → <code inline="">['commitConvention', 'useGitmoji']</code></p></li></ul><h4>주요 함수</h4><ul><li><p><code inline="">updatePrimitiveFieldAction</code>: string/number/boolean 값 변경</p></li><li><p><code inline="">updateSelectorPickAction</code>: 단일 선택 <code inline="">selectedId</code> 변경</p></li><li><p><code inline="">updateMultiSelectorPickAction</code>: 다중 선택 <code inline="">selectedIds</code> 변경</p></li><li><p><code inline="">upsertOptionAction</code> / <code inline="">removeOptionAction</code>: 옵션 항목 추가/삭제</p></li></ul><hr><h2>5. 아키텍처 요약</h2><ul><li><p><strong>Yjs Doc</strong>: 진짜 데이터(동기화/일관성/병합의 근원)</p></li><li><p><strong>Hocuspocus</strong>: 네트워크 전파 + Awareness</p></li><li><p><strong>Zustand</strong>: UI를 위한 캐시/읽기 모델 + 렌더 최적화</p></li><li><p><strong>React UI</strong>: Store 구독 후 렌더링 (직접 Doc 수정 금지)</p></li></ul><p><strong>데이터 흐름</strong></p><ul><li><p>Write: UI → Action → <code inline="">doc.transact()</code> → Yjs 업데이트</p></li><li><p>Read: Yjs Observer → Transform(JSON) → Zustand → React 렌더</p></li></ul><hr></body></html>