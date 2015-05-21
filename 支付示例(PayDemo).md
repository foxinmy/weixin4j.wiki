### JSAPI支付
    public JSONObject jsPay() {
      JSONObject obj = new JSONObject();
      WeixinMpAccount weixinAccount = JSON.parseObject(
          ConfigUtil.getValue("account"), WeixinMpAccount.class);
      // V3 支付
      PayPackage payPackage = new PayPackageV3(weixinAccount, "用户openid",
          "商品描述", "系统内部订单号", 1d, "IP地址", TradeType.JSAPI);
      // V2 支付
      payPackage = new PayPackageV2("商品描述", weixinAccount.getPartnerId(),
          "系统内部订单号", 1d, "回调地址", "IP地址");
      payPackage.setAttach("ID");
      String jspay = null;
      try {
        jspay = PayUtil.createPayJsRequestJson(payPackage, weixinAccount);
      } catch (PayException e) {
        log.error("create jspay error,{}", weixinAccount, e);
      }
      if (StringUtil.isBlank(jspay)) {
        obj.put("code", "-2");
        obj.put("msg", "创建支付链接失败！");
        return obj;
      }
      obj.put("code", "0");
      obj.put("jspay", jspay);

      /*
       * 编辑收货地址 SnsToken token = (SnsToken) getSession("AccessToken");
       * obj.put("editaddress", PayUtil.createAddressRequestJson(
       * wx.getAppId(), getFullLoction(), token.getAccess_token()));
       */
      log.info("js pay....{}", obj);
      return obj;
    }