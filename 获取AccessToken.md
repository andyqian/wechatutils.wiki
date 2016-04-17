1. 可以通过 Connection对象中的 getAccessTokenObject 方法来获取 AccessToken，该方法的传参是 key,secret,可在公众号后台进行获取
``` 
  /**
	 * 获取授权信息
	 * @param key	        appkey		
	 * @param secret	secret
	 * @return		result.success==true时,result.obj为accessToken对象  否则为 result.obj=错误提示信息 
	 * 		        result.msg= 原始返回数据
	 */
	public WechatResult getAccessTokenObject(String key,String secret){
		WechatResult result = new WechatResult();
		String jsonData = getAccessToken(key,secret);
		JSONObject object = JSONObject.parseObject(jsonData);
		if(object.containsKey("access_token")){
			AccessToken token = ConvertJsonUtils.jsonToJavaObject(jsonData,AccessToken.class);
			result.setSuccess(true);
			result.setObj(token);
		}else{
			result.setObj(jsonData);
		}
		result.setMsg(jsonData);
		return result;
	}
```
2. 也可以使用如下代码来获取json数据
``` 
public String getAccessToken(String key, String secret) {
		TreeMap<String, String> map = new TreeMap<String, String>();
		map.put("grant_type", "client_credential");
		map.put("appid", key);
		map.put("secret", secret);
		String result = HttpDefaultExecute("GET", token_path, map, "");
		return result;
	}
```