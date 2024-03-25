- 제가 데이터베이스 연동을 테스트 했을 때 사용한 코드입니다.

```
package database;

import java.sql.*;

public class Database {
    private static Connection con = null;

    public static void connect() {
        String server = "localhost"; // 서버 주소
        String database = "library_system"; // 데이터베이스 이름
        String user_name = "root"; // 접속자 id
        String password = "1234"; // 접속자 pw

        // JDBC 드라이버 로드
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
        } catch (ClassNotFoundException e) {
            System.err.println("JDBC 드라이버를 로드하는데에 문제 발생" + e.getMessage());
            e.printStackTrace();
            return;
        }

        // 데이터베이스 접속
        try {
            con = DriverManager.getConnection("jdbc:mysql://" + server + "/" + database + "?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC", user_name, password);
            System.out.println("연결 완료");
        } catch(SQLException e) {
            System.err.println("연결 오류" + e.getMessage());
            e.printStackTrace();
        }
    }

    public static void disconnect() {
        // 접속 종료
        try {
            if(con != null && !con.isClosed()) {
                con.close();
                System.out.println("연결 종료");
            }
        } catch (SQLException e) {
            System.err.println("연결 종료 오류" + e.getMessage());
            e.printStackTrace();
        }
    }

    public static Connection getConnection() {
        try {
            if (con == null || con.isClosed()) {
                connect();
            }
        } catch (SQLException e) {
            System.err.println("데이터베이스 연결 오류 발생: " + e.getMessage());
            e.printStackTrace();
        }
        return con;
    }
}
```