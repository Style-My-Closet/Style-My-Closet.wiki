<html>
<body>
<!--StartFragment--><hr data-start="15" data-end="18">
<h3 data-start="20" data-end="64">1. <code data-start="27" data-end="64">@ExtendWith</code></h3>
<ul data-start="66" data-end="266">
<li data-start="66" data-end="98">
<p data-start="68" data-end="98"><strong data-start="68" data-end="75">용도:</strong> 순수 Mockito 기반 단위 테스트용.</p>
</li>
<li data-start="99" data-end="179">
<p data-start="101" data-end="179"><strong data-start="101" data-end="108">동작:</strong> Mockito를 활성화해서 <code data-start="124" data-end="131">@Mock</code>, <code data-start="133" data-end="147">@InjectMocks</code> 같은 어노테이션으로 직접 Mock 객체를 만들고 주입함.</p>
</li>
<li data-start="180" data-end="222">
<p data-start="182" data-end="222"><strong data-start="182" data-end="195">스프링 컨텍스트:</strong> 아예 안 띄움! 스프링 없이 단독으로 테스트함.</p>
</li>
<li data-start="223" data-end="266">
<p data-start="225" data-end="266"><strong data-start="225" data-end="231">예:</strong> 서비스나 컨트롤러 내부 로직만 빠르게 테스트할 때 주로 사용.</p>
</li>
</ul>
<hr data-start="268" data-end="271">
<h3 data-start="273" data-end="332">2. <code data-start="280" data-end="332">@WebMvcTest</code></h3>
<ul data-start="334" data-end="563">
<li data-start="334" data-end="369">
<p data-start="336" data-end="369"><strong data-start="336" data-end="343">용도:</strong> 스프링 MVC 웹 레이어(컨트롤러) 테스트용.</p>
</li>
<li data-start="370" data-end="437">
<p data-start="372" data-end="437"><strong data-start="372" data-end="379">동작:</strong> 스프링 테스트 컨텍스트를 부분적으로 띄워서, 웹 관련 빈(컨트롤러, MVC 설정, 필터 등)만 로딩함.</p>
</li>
<li data-start="438" data-end="516">
<p data-start="440" data-end="516"><strong data-start="440" data-end="453">스프링 컨텍스트:</strong> 컨트롤러만 띄움, 서비스나 레포지토리는 안 띄움 → 필요하면 <code data-start="488" data-end="499">@MockBean</code>으로 Mock 빈 등록해야 함.</p>
</li>
<li data-start="517" data-end="563">
<p data-start="519" data-end="563"><strong data-start="519" data-end="525">예:</strong> HTTP 요청-응답, JSON 직렬화, 컨트롤러 레벨 검증에 적합.</p>
</li>
</ul>
<hr data-start="565" data-end="568">
<html>
<body>
<img width="958" height="494" alt="image" src="https://github.com/user-attachments/assets/e4c62596-b599-4e9a-82d4-e19e64e6e49c" />

</body></html><!--EndFragment-->
</body>
</html>

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed">
<hr data-start="1462" data-end="1465">
<h3 data-start="1467" data-end="1476">예를 들면</h3>
<ul data-start="1478" data-end="1669">
<li data-start="1478" data-end="1588">
<p data-start="1480" data-end="1588"><code data-start="1480" data-end="1517">@ExtendWith(MockitoExtension.class)</code> → <code data-start="1520" data-end="1539">WeatherController</code>를 직접 new 해서 서비스 Mock을 주입하고, 메서드 직접 호출해서 단위로 테스트</p>
</li>
<li data-start="1589" data-end="1669">
<p data-start="1591" data-end="1669"><code data-start="1591" data-end="1604">@WebMvcTest</code> → 스프링이 컨트롤러 빈 만들어주고, MockMvc로 실제 HTTP 요청 시뮬레이션 하면서 컨트롤러 동작 테스트</p></li></ul><!--EndFragment-->

@WebMvcTest는 스프링 컨텍스트를 띄워서 컨트롤러 빈을 생성하고 관련 의존성도 스프링 빈으로 주입 받는 구조.
그래서 컨트롤러가 의존하는 서비스나 매퍼 같은 빈을 @MockBean 등으로 반드시 등록해줘야 해. 안 하면 주입 못 해서 애플리케이션 컨텍스트가 로딩 안 되고 테스트가 실패한다.

반면에 @ExtendWith(MockitoExtension.class)는 스프링 컨텍스트를 띄우지 않고,
직접 @Mock 객체 만들고 @InjectMocks로 주입해 테스트하기 때문에,
의존성도 직접 만들어서 넣어주면 되고, 컨트롤러뿐 아니라 서비스도 자유롭게 단위 테스트 가능하다.
</body>
</html>

