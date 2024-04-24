Spring Security
 - 인증과 인가를 담당하는 스프링 프레임워크

 1) Spring Security
  Client <-> Filter <-> FilterChain Proxy <-> Filter <-> Servlet
                              |
                 filter <-> filter <-> filter    

  - filterChain Proxy라는 물리 filter가 한 개의 필터 흐름을 끼워 넣는데, 이 프록시는 내부적으로
    filterChain 이라는 filter의 복합체 여러개를 가지며 FilterChain 한 개는 많은 Filter을 가진다.



