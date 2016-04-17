1. 获取AccessToken,可以调用如下方法
`public WechatResult getAccessTokenObject(String key,String secret){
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
	}`