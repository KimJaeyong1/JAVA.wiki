```
<%@ page contentType="text/html; charset=UTF-8" %>
<%@ page import="java.sql.DriverManager" %>
<%@ page import="java.sql.Connection" %>
<%@ page import="java.sql.Statement" %>
<%@ page import="java.sql.ResultSet" %>
<%@ page import="java.sql.SQLException" %>

<html>
<head><title>토트넘 핫스퍼 스쿼드</title></head>
<body>

TOTTENHAMHOTSPUR_SQUAD
<table width="100%" border="1">
<tr>
	<td>포지션</td><td>이름</td><td>나이</td>
</tr>
<%
	// 1. JDBC 드라이버 로딩	
	Class.forName("oracle.jdbc.driver.OracleDriver");
	
	Connection conn = null;
	Statement stmt = null;
	ResultSet rs = null;
	
	try {
		String jdbcDriver = "jdbc:oracle:thin:@127.0.0.1:1521:orcl";
		// String jdbcDriver = "jdbc:oracle:thin:@localhost:1521:orcl";

		String dbUser = "scott";
		String dbPass = "tiger";
		
		String sql = "SELECT * FROM TOTTENHAMHOTSPUR_SQUAD ORDER BY ID";
		
		// 2. 데이터베이스 커넥션 생성
		conn = DriverManager.getConnection(jdbcDriver, dbUser, dbPass);
		
		// 3. Statement 생성
		stmt = conn.createStatement();
		
		// 4. 쿼리 실행
		rs = stmt.executeQuery(sql);
		
		// 5. 쿼리 실행 결과 출력
		while(rs.next()) {
%>
<tr>
	<td><%= rs.getString("POSITION") %></td>
	<td><%= rs.getString("NAME") %></td>
	<td><%= rs.getString("AGE") %></td>
</tr>
<%
		}
	} catch(SQLException ex) {
		out.println(ex.getMessage());
		ex.printStackTrace();
	} finally {
		// 6. 사용한 Statement 종료
		if(rs != null) try { rs.close(); } catch(SQLException ex) {}
		if(stmt != null) try { stmt.close(); } catch(SQLException ex) {}
		
		// 7. 커넥션 종료
		if(conn != null) try { conn.close(); } catch(SQLException ex) {}
	}
%>
</table>

</body>
</html>
```