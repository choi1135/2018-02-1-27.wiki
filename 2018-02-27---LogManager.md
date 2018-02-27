package com.huawei.netcare.pub.log.manager;

import java.util.HashMap;
import java.util.Map;

import org.apache.commons.lang.StringUtils;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.huawei.netcare.lib.basic.util.EncryptDecryptUtil;
import com.huawei.netcare.lib.util.CodeCCUtils;
import com.huawei.netcare.lib.util.PropertyUtil;
import com.huawei.netcare.lite.common.authority.HttpTokenUtil;

import net.sf.json.JSONObject;

/**
 * 
 */
public class LogManager
{
    private static final Logger LOG = LoggerFactory.getLogger(LogManager.class);
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @return
     * @see [类、类#方法、类#成员]
     */
    private static String getAddLogUrl()
    {
        //fortify修改
        String ip = PropertyUtil.getPropertyValue("deploy_config/netcare_lite_config.properties", "netcare.lite.manage.web").trim();
        if(StringUtils.isBlank(ip))
        {
            ip = PropertyUtil.getPropertyValue("product_config/sso.properties", "netcare.lite.manage.web").trim();
        }
        //  Properties props = PropertiesUtils.readProperties("wsConfig.properties");
        //String ip = props.getProperty("netcare.lite.manage.web.server.url"); 
        String url = "";
        if (ip != null)
        {
            url = ip + "/logserverinfo/insertloginfo.do";
        }
        return url;
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param userName
     * @param userType
     * @param operType
     * @param operObject
     * @param operResult
     * @param detail
     * @param ipAddress
     * @param operatorName
     * @param request
     * @see [类、类#方法、类#成员]
     */
    public static void inserLogInfo(String userName, String userType, String operType, String operObject,
        String operResult, String detail, String ipAddress, String operatorName)
    {
        try
        {
            Map<String, Object> paramMap = new HashMap<String, Object>();
            
            // 对 IP、用户名、用户类型进行加密处理
            ipAddress = EncryptDecryptUtil.encrypt(EncryptDecryptUtil.INTERNAL_COMMON_MODULE, ipAddress); 
            userName = EncryptDecryptUtil.encrypt(EncryptDecryptUtil.INTERNAL_COMMON_MODULE, userName); 
            userType = EncryptDecryptUtil.encrypt(EncryptDecryptUtil.INTERNAL_COMMON_MODULE, userType); 
            
            paramMap.put("operType", operType);
            paramMap.put("operObject", operObject);
            paramMap.put("operResult", operResult);
            paramMap.put("detail", detail);
            paramMap.put("ipAddress", ipAddress);
            paramMap.put("operatorName", operatorName);
            paramMap.put("userName", userName);
            paramMap.put("userType", userType);
            addLog(paramMap);
        }
        catch (Exception e)
        {
            CodeCCUtils.errorLog(LOG, "LogManager inserLogInfo error!");
        }
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param map
     * @param request
     * @see [类、类#方法、类#成员]
     */
    private static void addLog(Map<String, Object> map)
    {
        Map<String, String> parmMap = new HashMap<String, String>();
        parmMap.put("parmString", JSONObject.fromObject(map).toString());
        HttpTokenUtil.doPostWithToken(getAddLogUrl(), parmMap);
    }
    
}
