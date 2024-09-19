<p>
<code>문제상황</code> <br>
 Gateway 프로젝트에서 auth서비스에서 토큰검증 api를 요청하여 검증을 하고, 
USER CRUD 구현시 ResponseBody에 An expected CSRF token cannot be found 출력
</p>
</br>

<p>
<code>해결방안</code>
<ol>
<li> <p>
auth프로젝트에 있는
 WebSecurityConfig파일에서 <br>
<code>http.csrf().disable().build()</code>
를 추가해주었다.
</P></li>

<li> <p>
build.gradle에서 spring security 의존성을 제거하였다. <br>
<code>// implementation 'org.springframework.boot:spring-boot-starter-security' </code>
<br>주석처리 하였음.
</P></li>

</ol>

<p>
<code>문제의 이유</code> <br>
회원가입, 로그인은 가능하나 user crud api가 계속해서 실행이 되지 않았습니다. <br>
Gateway 애플리케이션 로그도 찍히지 않고 ResponseBody에 an expected csrf token cannot be found 만 출력되었습니다. <br>
csrf.disable() 코드를 작성해도 계속해서 에러가 발생하였고, 
스프링시큐리티 의존성을 제거하였더니 에러가 발생하지 않았습니다.<br> 그 이유는
gateway에서 auth api를 호출하여 토큰값을 넘겨줄때 spring Security는 기본적으로 csrf옵션을 제공하기때문에 csrf.disable()코드가 적용되지않았습니다.<br>


</p>