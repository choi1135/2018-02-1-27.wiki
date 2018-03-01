package com.huawei.netcare.lite.common.authority;

import java.util.HashMap;
import java.util.Iterator;
import java.util.Map;

import javax.servlet.http.HttpServletRequest;

import org.dom4j.Document;
import org.dom4j.Element;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.huawei.netcare.lib.basic.util.EncryptDecryptUtil;
import com.huawei.netcare.lib.basic.util.StringUtilEx;
import com.huawei.netcare.lib.config.service.CommCfgService;
import com.huawei.netcare.lib.config.util.Config;
import com.huawei.netcare.lib.config.util.NetCareConfigurations;
import com.huawei.netcare.lib.util.StringUtil;
import com.huawei.netcare.pub.constant.PubConstants;
import com.huawei.netcare.pub.dto.InterFaceXmlDto;

/**
 * 纵向越权鉴权工具类
 */
public class AuthorityUtils
{
    private static final Logger LOG = LoggerFactory.getLogger(AuthorityUtils.class);
    
    /**
     * interfaceName
     */
    private static final String INTERFACENAME = "interfaceName";
    
    /**
     * URL
     */
    private static final String URL = "url";
    
    /**
     * PRODUCT
     */
    private static final String PRODUCT = "product";
    
    /**
     * ALIA
     */
    private static final String ALIA = "alia";
    
    /**
     * DESCRIPTION
     */
    private static final String DESCRIPTION = "description";
    
    /**
     * lock
     */
    private static Object lock = new Object();
    
    /**
     * cfgService
     */
    private static CommCfgService cfgService;
    
    /**
     * 接口清单配置文件
     */
    public static final String AUTHORITY_UTIL_XML = "netcare-authority-util/netcare_interface_typeAlia.xml";
    
    /**
     * CommCfgService
     * <功能详细描述>
     * @return
     * @see [类、类#方法、类#成员]
     */
    public static CommCfgService getCommCfgService()
    {
        synchronized (lock)
        {
            if (cfgService == null)
            {
                cfgService = new CommCfgService(AUTHORITY_UTIL_XML);
                cfgService.init();
            }
            return cfgService;
        }
    }
    
    /**
     * 读取鉴权的url地址
     * @return
     */
    public static String getAuthUrl()
    {
        Document doc = getFilterDocFromNetCareConfig();
        Element rootEle = doc.getRootElement();
        Element noAuthoriryEle = rootEle.element(PubConstants.AUTH_URL);
        String authUrl = noAuthoriryEle.getTextTrim();
        return authUrl;
    }
    
    /**
     * 读取需要过滤的请求资源后缀名
     * @return
     */
    public static String[] getExcludeSuffixs()
    {
        Document doc = getFilterDocFromNetCareConfig();
        Element rootEle = doc.getRootElement();
        Element noAuthoriryEle = rootEle.element(PubConstants.EXCLU_SUFFIXS);
        String excludeSuffixs = noAuthoriryEle.getTextTrim();
        return excludeSuffixs.split(PubConstants.SPLITTER_TAG);
    }
    
    /**
     * 读取需要过滤的请求资源后缀名
     * @return
     */
    public static Map<String, String> getExcludeSuffixsMap()
    {
        Document doc = getFilterDocFromNetCareConfig();
        Element rootEle = doc.getRootElement();
        Element noAuthoriryEle = rootEle.element(PubConstants.EXCLU_SUFFIXS);
        String excludeSuffixs = noAuthoriryEle.getTextTrim();
        String[] suffixs = excludeSuffixs.split(PubConstants.SPLITTER_TAG);
        Map<String, String> map = new HashMap<>();
        for (String str : suffixs)
        {
            map.put(str, str);
        }
        return map;
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @return
     * @see [类、类#方法、类#成员]
     */
    private static Document getFilterDocFromNetCareConfig()
    {
        CommCfgService service = getCommCfgService();
        return service.getDom4jDoc();
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param paramMap
     * @param userName
     * @param authorityName
     * @param ip
     * @see [类、类#方法、类#成员]
     */
    private static void setParamMap(Map<String, String> paramMap, String userName, String authorityName, String ip)
    {
        // 用户名进行加密
        userName = EncryptDecryptUtil.encrypt(EncryptDecryptUtil.INTERNAL_COMMON_MODULE, userName);
        // IP 进行加密
        ip = EncryptDecryptUtil.encrypt(EncryptDecryptUtil.INTERNAL_COMMON_MODULE, ip);
        //对 authorityName 进行加密
        authorityName = EncryptDecryptUtil.encrypt(EncryptDecryptUtil.INTERNAL_COMMON_MODULE, authorityName);
        paramMap.put(PubConstants.SYMBOL_USERNAME, userName);
        paramMap.put(PubConstants.AUTHORITY_NAME, authorityName);
        paramMap.put(PubConstants.IP, ip);
    }
    
 
    
    /**
     * 请求的 uri 是否是需要过滤的后缀名
     * @param uri
     * @param excludeSuffixMap
     * @return
     */
    public static boolean uriContainsExcludeSuffixs(String uri, Map<String, String> excludeSuffixMap)
    {
        boolean bFlag = false;
        if (uri.contains(PubConstants.POINT_TAG))
        {
            String key = uri.substring(uri.lastIndexOf(PubConstants.POINT_TAG));
            if (excludeSuffixMap.containsKey(key))
            {
                bFlag = true;
            }
        }
        
        return bFlag;
    }
    
    /**
     * 获取配置文件中配置的接口清单别名
     * @param map
     * @param req
     * @return
     */
    public static String getAliaURL(Map<String, InterFaceXmlDto> map, HttpServletRequest req)
    {
        String url = req.getRequestURI();
        String realURl = url;
        if (map.containsKey(url))
        {
            realURl = map.get(url).getAlia();
        }
        return realURl;
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param map
     * @param req
     * @return
     * @see [类、类#方法、类#成员]
     */
    public static String getCallItfAliaURL(Map<String, InterFaceXmlDto> map, HttpServletRequest req)
    {
        String url = req.getRequestURI();
        String realUrl = url;
        String requestProductValue = req.getParameter(PRODUCT);
        String requestInterfaceNameValue = req.getParameter(INTERFACENAME);
        String key = requestInterfaceNameValue + "_" + requestProductValue;
        if (map.containsKey(key))
        {
            InterFaceXmlDto interFaceXmlDto = map.get(key);
            realUrl = interFaceXmlDto.getAlia();
        }
        return realUrl;
    }
    
    /**
     * 没有权限时跳转的url
     * @return
     */
    public static String getRedirectUrl()
    {
        String redirectUrl = "";
        Document doc = getFilterDocFromNetCareConfig();
        Element rootEle = doc.getRootElement();
        Element noAuthoriryEle = rootEle.element(PubConstants.NOAUTHORIRY);
        redirectUrl = noAuthoriryEle.element(PubConstants.REDIRCT_URL).getTextTrim();
        return redirectUrl;
    }
    
    /**
     * 读取接口鉴权白名单,无需鉴权的url
     * @return
     */
    public static Map<String, String> getWhiteUrlMap()
    {
        Document doc = getFilterDocFromNetCareConfig();
        Element rootEle = doc.getRootElement();
        Element urlEle = rootEle.element(PubConstants.WHITE_URL_ELENAME);
        Iterator<Element> ita = urlEle.elementIterator();
        Map<String, String> map = new HashMap<>();
        while (ita.hasNext())
        {
            Element type = (Element)ita.next();
            String whiteUrl = type.getTextTrim();
            map.put(whiteUrl, whiteUrl);
        }
        return map;
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param Eletype
     * @return
     * @see [类、类#方法、类#成员]
     */
    public static Map<String, InterFaceXmlDto> readInterfaceAliaXmlToMap(String Eletype)
    {
        Document doc = getFilterDocFromNetCareConfig();
        Map<String, InterFaceXmlDto> map = new HashMap<>();
        Element rootEle = doc.getRootElement();
        Element urlEle = rootEle.element(Eletype);
        Iterator<Element> ita = urlEle.elementIterator();
        while (ita.hasNext())
        {
            Element type = (Element)ita.next();
            InterFaceXmlDto faceXmlDto = new InterFaceXmlDto();
            setInterFaceXmlDto(faceXmlDto, type, Eletype);
            if (StringUtilEx.equals(Eletype, PubConstants.CALLIF_LIST))
            {
                map.put(faceXmlDto.getInterfaceName() + "_" + faceXmlDto.getProduct(), faceXmlDto);
            }
            else
            {
                map.put(faceXmlDto.getUrl(), faceXmlDto);
            }
        }
        return map;
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param faceXmlDto
     * @param ele
     * @param Eletype
     * @see [类、类#方法、类#成员]
     */
    private static void setInterFaceXmlDto(InterFaceXmlDto faceXmlDto, Element ele, String Eletype)
    {
        if (StringUtilEx.equals(Eletype, PubConstants.CALLIF_LIST))
        {
            if (!StringUtil.isBlankStr(ele.attributeValue(PRODUCT)))
            {
                faceXmlDto.setProduct(ele.attributeValue(PRODUCT));
            }
            if (!StringUtil.isBlankStr(ele.attributeValue(INTERFACENAME)))
            {
                faceXmlDto.setInterfaceName(ele.attributeValue(INTERFACENAME));
            }
        }
        else
        {
            if (!StringUtil.isBlankStr(ele.attributeValue(URL)))
            {
                faceXmlDto.setUrl(ele.attributeValue(URL));
            }
        }
        
        //此处为共同的属性
        if (!StringUtil.isBlankStr(ele.attributeValue(ALIA)))
        {
            faceXmlDto.setAlia(ele.attributeValue(ALIA));
        }
        if (!StringUtil.isBlankStr(ele.attributeValue(DESCRIPTION)))
        {
            faceXmlDto.setDescription(ele.attributeValue(DESCRIPTION));
        }
    }
    
    /**
     * 根据key读取值
     * @param key
     * @param config_file_name
     * @return
     */
    public static String getConfigValue(String key, String config_file_name)
    {
        Config config = NetCareConfigurations.getConfig(config_file_name);
        return config.getValue(key);
    }
}
