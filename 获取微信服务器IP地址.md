1,可以通过Connection对象中的 getCallBackIp(String accessToken) 来获取微信服务器Ip地址，
调用实例:
``` 
 /**
   * 获取服务器ip
   * 返回结果
 */
@Test
   public void testGetCallBackIp(){
       Connection conn = new Connection();
	String result = conn.getCallBackIp("您的AccessToken");
	System.out.println("result--->"+result);
}	
```
返回结果为:
``` 
{"ip_list":["101.226.62.77","101.226.62.78","101.226.62.79","101.226.62.80","101.226.62.81","101.226.62.82","101.226.62.83","101.226.62.84","101.226.62.85","101.226.62.86","101.226.103.59","101.226.103.60","101.226.103.61","101.226.103.62","101.226.103.63","101.226.103.69","101.226.103.70","101.226.103.71","101.226.103.72","101.226.103.73","140.207.54.73","140.207.54.74","140.207.54.75","140.207.54.76","140.207.54.77","140.207.54.78","140.207.54.79","140.207.54.80"]}。
```
2,内部代码实现
``` 
       /**
	 * 获取微信服务ip地址
	 * 
	 * @param token
	 * @return
	 */
	public String getCallBackIp(String token) {
		TreeMap<String, String> map = new TreeMap<String, String>();
		map.put("access_token", token);
		String result = HttpDefaultExecute("GET", backIp_path, map, "");
		return result;
	}
```
注意事项:  
① 在这里需要注意的是AccessToken的时效性。