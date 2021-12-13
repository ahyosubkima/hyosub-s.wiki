#회원 가입페이지

login.jsp

onclick으로  RegAccountC로 이동

```jsp
<button type="button" class="loginBtn" onclick="location.href='RegAccountC'">회원가입</button>
```

RegAccountC

reg.jsp로 이동

```java

AccountDAO.loginCheck(request); // 세션확인기능
		
		request.setAttribute("contentpage", "reg.jsp");
		request.getRequestDispatcher("index.jsp").forward(request, response);
		
```

reg.jsp

RegAccountC로 제출/ File이 있기때문에 method:post , enctype을 multipart로

```jsp
<form action="RegAccountC" onsubmit="return check()" name="myForm" method="post" enctype="multipart/form-data">
		<table id="regTbl">
			<tr>
				<td colspan="2" id="title">회원 가입</td>
			</tr>
			<tr>
				<td class="regTd1">이름</td>
				<td class="regTd2"><input name="name" required="required"></td>
			</tr>
			<tr>
				<td class="regTd1">ID</td>
				<td class="regTd2"><input name="id" placeholder="한글x, 5글자 이상"></td>
			</tr>
			<tr>
				<td class="regTd1">PW</td>
				<td class="regTd2"><input name="pw" type="password" placeholder="3글자 이상, 대,소,숫 1포함"></td>
			</tr>
			<tr>
				<td class="regTd1">PW 확인</td>
				<td class="regTd2"><input name="pw" type="password"></td>
			</tr>
			<tr>
				<td class="regTd1">성별</td>
				<td class="regTd2">남<input type="radio" name="gender" checked="checked" value="남">
				 여<input type="radio" name="gender" value="여"></td>
			</tr>
			<tr>
				<td class="regTd1">주소</td>
				<td class="regTd2"><select name="addr">
						<option value="seoul">서울</option>
						<option value="kyeonggi">경기</option>
						<option value="busan">부산</option>
						<option value="etc">기타</option>
				</select></td>
			</tr>
			<!-- <tr>
				<td>주소</td>
				<td><select multiple="multiple" size="3">
						<option value="seoul">서울</option>
						<option value="kyeonggi">경기</option>
						<option value="busan">부산</option>
						<option value="etc">기타</option>
				</select></td>
			</tr> -->
			<tr>
				<td class="regTd1">관심사</td>
				
				<td class="regTd2">요리<input type="checkbox" name="interest" value="cook">
					운동<input type="checkbox" name="interest" value="excer">
					게임<input type="checkbox" name="interest" value="game">
					개발<input type="checkbox" name="interest" value="dev">
				</td>
			
			</tr>
			<tr>
				<td class="regTd1">자기소개</td>
				<td class="regTd2"><textarea name="textArea"></textarea></td>
			</tr>
			<tr>
				<td class="regTd1">프사</td>
				<td class="regTd2"><input type="file" placeholder="jpg, png" name="img"></td>
			</tr>
			<tr>
				<td colspan="2"><button id="regBtn">가입!</button></td>
			</tr>
		</table>
	</form>
```

RegAccount post

등록메소드 실행

```java


		AccountDAO.reg(request);
		
		AccountDAO.loginCheck(request);
		request.setAttribute("contentpage", "home.jsp");
		request.getRequestDispatcher("index.jsp").forward(request, response);
```

reg함수

multipartrequest사용, 배열은getparameterValues로 파일명은getFilesystemName으로 받을 것.

interest의 경우 checkbox. 즉 중복입력이 가능하므로 배열로 받고 배열내용을 DB에 입력하기 위해서

for문으로 풀어서 "!' 문자로구분하여 하나의 문자열로 해서 집어넣는다.

```java
public static void reg(HttpServletRequest request) {

		Connection con =null;
		PreparedStatement pstmt = null;
		String sql = "insert into account values (?,?,?,?,?,?,?,?)";
		try {
			
			con = DBManager.connect();
			pstmt = con.prepareStatement(sql);
			
			String path = request.getSession().getServletContext().getRealPath("file");
			System.out.println(path);
			MultipartRequest mr = new MultipartRequest(request, path,31457280,"utf-8",new DefaultFileRenamePolicy());
			
			
			
			String name = mr.getParameter("name");
			String id = mr.getParameter("id");
			String pw = mr.getParameter("pw");
			String gender = mr.getParameter("gender");
			String addr = mr.getParameter("addr");
			String[] interest = mr.getParameterValues("interest");
			String introduce = mr.getParameter("textArea");
			String img = mr.getFilesystemName("img");
			String interest2="";
			
			if (interest !=null) {
				for (String s : interest) {
					interest2 += s+ "!";
				}
				
			}else {
				interest2 = "관심사 없음";
			}
			
			if (introduce.length() == 0) { //자기소개 없으면 null이 아니고 공백으로나옴

				System.out.println("처리완료");
				introduce = "...";
			}
			
			System.out.println(name);
			System.out.println(id);
			System.out.println(pw);
			System.out.println(gender);
			System.out.println(addr);
			System.out.println(interest);
			
			System.out.println(introduce);
			System.out.println(img);
			
			pstmt.setString(1, name);
			pstmt.setString(2, id);
			pstmt.setString(3, pw);
			pstmt.setString(4, gender);
			pstmt.setString(5, addr);
			pstmt.setString(6, interest2);
			pstmt.setString(7, introduce);
			pstmt.setString(8, img);
			
			if(pstmt.executeUpdate()==1) {
				System.out.println("등록성공");
			}else {
				System.out.println("등록실패");
				
			}
			
		} catch (Exception e) {
			e.printStackTrace();
		}
		finally {
			DBManager.close(con, pstmt, null);
		}

```

# 회원정보수정하기







