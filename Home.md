1. 可以通过 Connection对象中的 getAccessTokenObject 方法来获取 AccessToken，该方法的传参是 key,secret,可在公众号后台进行获取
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