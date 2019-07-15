# Servlet与JSP九大内置对象的关系

## JSP对象 怎样获得

1. out
out->response.getWriter;

2. request
对应Service方法的request参数

3. response
对应response参数

4. session
request.getSession

5. application
getServletContext

6. exception
Throwable

7. page
this

8. pageContext
PageContext

9. Config
getServletConfig

Follow link is about the detail:
https://www.cnblogs.com/keyi/p/7636760.html