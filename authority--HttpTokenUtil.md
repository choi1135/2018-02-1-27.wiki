package com.huawei.netcare.lite.common.authority;

import java.io.IOException;
import java.io.UnsupportedEncodingException;
import java.net.MalformedURLException;
import java.net.URISyntaxException;
import java.nio.ByteBuffer;
import java.nio.CharBuffer;
import java.nio.charset.Charset;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.Iterator;
import java.util.List;
import java.util.Map;
import java.util.Map.Entry;

import javax.servlet.http.Cookie;
import javax.servlet.http.HttpServletRequest;

import org.apache.commons.codec.binary.Base64;
import org.apache.commons.configuration.Configuration;
import org.apache.commons.lang.ObjectUtils;
import org.apache.commons.lang.StringUtils;
import org.apache.http.Consts;
import org.apache.http.HttpEntity;
import org.apache.http.HttpResponse;
import org.apache.http.NameValuePair;
import org.apache.http.client.config.RequestConfig;
import org.apache.http.client.entity.UrlEncodedFormEntity;
import org.apache.http.client.methods.HttpDelete;
import org.apache.http.client.methods.HttpGet;
import org.apache.http.client.methods.HttpPost;
import org.apache.http.client.methods.HttpPut;
import org.apache.http.entity.StringEntity;
import org.apache.http.impl.client.CloseableHttpClient;
import org.apache.http.message.BasicNameValuePair;
import org.apache.http.util.EntityUtils;
import org.owasp.esapi.ESAPI;
import org.owasp.esapi.errors.EncodingException;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.huawei.netcare.lib.basic.util.EncryptDecryptUtil;
import com.huawei.netcare.lib.basic.util.StringUtilEx;
import com.huawei.netcare.lib.util.CodeCCUtils;
import com.huawei.netcare.lib.util.PropertyUtil;
import com.huawei.netcare.lib.util.SecurityString;
import com.huawei.netcare.lib.util.StringUtil;
import com.huawei.netcare.lite.common.constant.Constant;
import com.huawei.netcare.lite.common.util.HttpUtil.SSLClient;

import net.sf.json.JSONObject;

/**
 * 
 * <一句话功能简述> 使用 httpClient 发送GET、POST请求时,增加token认证,注意:decode时必须使用下面的decodeFormFields方法
 * <功能详细描述>
 * 
 */
public class HttpTokenUtil
{
    
    private static final Logger LOG = LoggerFactory
            .getLogger(HttpTokenUtil.class);
    
    // 配置文件中默认账号登录的 token 信息
    private static String login_token = "";
    
    // SSO 鉴权地址
    private static String sso_server_url = "";
    
    // 日志模块默认的用户名
    private static String preset_machine_username = "";
    
    // 日志模块默认的密码
    private static String preset_machine_passwd = null;
    
    /**
     * <使用httpclient发送post请求,附带token验证功能>
     * <功能详细描述>
     * @param url 目的端服务地址
     * @param mapParam 请求参数
     * @param request 用于获取登录后的token信息
     * @return
     * @see [类、类#方法、类#成员]
     */
    public static String doPostWithToken(String url,
        Map<String, String> mapParam)
    {
        // 发送post请求
        String result = httpWithToken(url, mapParam, "POST");
        return result;
    }
    
    /**
     * 
     * @param url
     * @param mapParam
     * @param request
     * @return
     */
    public static String doGetWithToken(String url,
        Map<String, String> mapParam)
    {
        String result = httpWithToken(url, mapParam, "GET");
        return result;
    }
    
    /**
     * 根据角色名称获取默认的用户登录 token
     * @param url
     * @param mapParam
     * @param roleName
     * @param method
     * @param request 
     * @return
     */
    private static String httpWithToken(String url,
        Map<String, String> mapParam, String method)
    {
        String result = "";
        // 获取用户 token
        String token = getToken();
        if (StringUtils.isNotBlank(token))
        {
            //执行要请求的接口
            Map<String, Object> resultMap1 = calllInterFace(token,
                    url,
                    method,
                    mapParam);
            //获取请求状态码
            String statusCode1 = ObjectUtils
                    .toString(resultMap1.get("statusCode"));
            if ("302".equals(statusCode1))
            {
                //请求状态码为302，说明token已过期
                //token已过期，删除缓存，重新获取
                // token 失效,重新登录获取 token
                token = getLoginToken();
                //再次执行接口请求
                resultMap1 = calllInterFace(token, url, method, mapParam);
                statusCode1 = ObjectUtils
                        .toString(resultMap1.get("statusCode"));
            }
            if ("200".equals(statusCode1))
            {
                //请求状态码为200，说明请求接口成功
                result = ObjectUtils.toString(resultMap1.get("result"));
            }
            else
            {
                CodeCCUtils.errorLog(LOG,
                        "httpWithToken get an error statusCode");
            }
        }
        else
        {
            CodeCCUtils.errorLog(LOG,
                    "Use a machine-machine account cannot log in to obtain token!");
        }
        return result;
    }
    
    private static Object obj = new Object();
    public static String getToken()
    {
        String token = "";
        if (StringUtils.isBlank(login_token))
        {
            synchronized (obj)
            {
                getLoginToken();
            }
        }
        token = login_token;
        return token;
    }
    
    public static void tokenInvalid()
    {
        synchronized (obj)
        {
            login_token = null;
        }
    }
    
    /**
     * 读取预置账号信息
     * @throws URISyntaxException 
     * @throws MalformedURLException 
     */
    private static void readPresetAccountInfo()
    {
        Configuration cfg = PropertyUtil.getPropertyConfig(
                "deploy_config/netcare_lite_config.properties");
        // sso 服务地址
        sso_server_url = cfg.getString("netcare.lite.sso.web");
        // 预置的机机账号用户名
        preset_machine_username = cfg.getString("preset.machine.username");
        // 预置的机机账号密码
        preset_machine_passwd = cfg.getString("preset.machine.password");
        
        if (StringUtils.isBlank(sso_server_url)
                || StringUtils.isBlank(preset_machine_username)
                || StringUtils.isBlank(preset_machine_passwd))
        {
            cfg = PropertyUtil
                    .getPropertyConfig("product_config/sso.properties");
            sso_server_url = cfg.getString("netcare.lite.sso.web");
            // 预置的机机账号用户名
            preset_machine_username = cfg.getString("preset.machine.username");
            // 预置的机机账号密码
            preset_machine_passwd = cfg.getString("preset.machine.password");
        }
    }
    
    // 获取默认账号登录的 token,并将 token 信息缓存起来
    private static String getLoginToken()
    {
        String token = "";
        
        // 从配置文件中读取相关参数
        readPresetAccountInfo();
        
        // 解密
        String password = EncryptDecryptUtil.decrypt(preset_machine_passwd);
        
        // 根据用户信息登录 sso 获取 token
        Map<String, String> paramMap = new HashMap<String, String>();
        paramMap.put("name", preset_machine_username);
        paramMap.put("pwd", password);
        paramMap.put("requestUrl", sso_server_url + "/login/index.jsp");
        
        Map<String, Object> resultMap = doPost(sso_server_url
                + "/login/verify.do", paramMap, null);
        String statusCode = resultMap.get("statusCode").toString();
        
        if ("200".equals(statusCode))
        {
            JSONObject result = JSONObject.fromObject(resultMap.get("result"));
            String requestResult = result.getString("result");
            if ("SUCCEED".equals(requestResult))
            {
                token = result.getString("token");
                // 将 token 信息缓存起来
                login_token = token;
            }
        }
        return token;
    }
    
    /**
     * 从 request 中获取token,并判断token是否是默认账号登录的
     * @param req
     * @return
     */
    public static boolean checkDefaultLoginToken(HttpServletRequest req)
    {
        //从cookie中获取授权令牌
        String token = getCookieValue("token", req);
        if (StringUtils.isBlank(token))
        {
            //cookie中没有token，从header中获取
            token = req.getHeader("token");
        }
        if (StringUtils.isNotBlank(token))
        {
            String userName = getLoginUserNameFromToken(token);
            if (StringUtilEx.isBlankStr(preset_machine_username))
            {
                readPresetAccountInfo();
            }
            if (StringUtils.isNotBlank(userName)
                    && StringUtils.equals(userName, preset_machine_username))
            {
                return true;
            }
        }
        return false;
    }
    
    /**
     * 获取预置账号信息
     * @return
     */
    public static String getLogDefaultUserName()
    {
        if (StringUtils.isBlank(preset_machine_username))
        {
            readPresetAccountInfo();
        }
        return preset_machine_username;
    }
    
    public static String getLoginUserNameFromToken(String token)
    {
        String userName = "";
        String decodeToken = "";
        try
        {
            decodeToken = ESAPI.encoder().decodeFromURL(token);
        }
        catch (EncodingException e)
        {
            return userName;
        }
        String[] splitToken = decodeToken.split("\\.");
        String claimString = decodeBase64(splitToken[1]);
        if (!StringUtils.isBlank(claimString))
        {
            JSONObject claim = JSONObject.fromObject(claimString);
            userName = ObjectUtils.toString(claim.get("userName"));
        }
        return userName;
    }
    
    private static String decodeBase64(String input)
    {
        byte[] decodeByte = Base64.decodeBase64(input);
        try
        {
            return new String(decodeByte, "UTF-8");
        }
        catch (UnsupportedEncodingException e)
        {
            return "";
        }
    }
    
    /* 调用业务接口
     * @param token
     * @param url
     * @param mapParam
     * @return
     */
    protected static Map<String, Object> calllInterFace(String token,
        String url, String method, Map<String, String> mapParam)
    {
        Map<String, Object> resultMap = new HashMap<String, Object>();
        if ("POST".equals(method))
        {
            resultMap = doPost(url, mapParam, token);
        }
        if ("GET".equals(method))
        {
            resultMap = doGet(url, mapParam, token);
        }
        return resultMap;
    }
    
    /**
     * 获取指定名称的 cookie
     * @param cookieName
     * @param req
     * @return
     */
    public static String getCookieValue(String cookieName,
        HttpServletRequest req)
    {
        String cookieValue = "";
        Cookie[] cookies = req.getCookies();
        if (null != cookies)
        {
            for (int i = 0; i < cookies.length; i++)
            {
                Cookie cook = cookies[i];
                if (cook.getName().equalsIgnoreCase(cookieName))
                {
                    cookieValue = cook.getValue();
                    return cookieValue;
                }
            }
        }
        return cookieValue;
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param url
     * @param map
     * @param token
     * @return
     * @see [类、类#方法、类#成员]
     */
    @SuppressWarnings({ "unchecked", "rawtypes" })
    public static Map<String, Object> doPost(String url,
        Map<String, String> map, String token)
    {
        CloseableHttpClient httpClient = null;
        HttpPost httpPost = null;
        String result = null;
        Map<String, Object> resultMap = new HashMap<String, Object>();
        try
        {
            httpClient = new SSLClient();
            url = StringUtil.canonicalPath(url);
            httpPost = new HttpPost(url);
            
            RequestConfig requestConfig = RequestConfig.custom()
                    .setSocketTimeout(5000)
                    .setConnectTimeout(5000)
                    .build();//设置请求和传输超时时间
            httpPost.setConfig(requestConfig);
            
            //将token设置到header中
            if (StringUtils.isNotBlank(token))
            {
                httpPost.setHeader("token", token);
            }
            List<NameValuePair> list = new ArrayList<NameValuePair>();
            Iterator iterator = map.entrySet().iterator();
            while (iterator.hasNext())
            {
                Entry<String, String> elem = (Entry<String, String>) iterator
                        .next();
                list.add(
                        new BasicNameValuePair(elem.getKey(), elem.getValue()));
            }
            if (list.size() > 0)
            {
                UrlEncodedFormEntity entity = new UrlEncodedFormEntity(list,
                        Constant.UTF_8);
                if (null != entity)
                {
                    httpPost.setEntity(entity);
                }
            }
            
            HttpResponse response = httpClient.execute(httpPost);
            if (response != null)
            {
                resultMap.put("statusCode",
                        response.getStatusLine().getStatusCode());
                HttpEntity resEntity = response.getEntity();
                if (resEntity != null)
                {
                    result = EntityUtils.toString(resEntity, Constant.UTF_8);
                }
                resultMap.put("result", result);
            }
        }
        catch (Exception ex)
        {
            CodeCCUtils.errorLog(LOG, "execute doPost error!");
        }
        finally
        {
            if (null != httpPost)
            {
                httpPost.releaseConnection();
            }
            if (null != httpClient)
            {
                try
                {
                    httpClient.close();
                }
                catch (IOException e)
                {
                    CodeCCUtils.errorLog(LOG, "close http client error !");
                }
            }
        }
        return resultMap;
    }
    
    /**
     * 
     * @param url
     * @param map
     * @param token
     * @return
     */
    public static Map<String, Object> doGet(String url, Map<String, String> map,
        String token)
    {
        CloseableHttpClient httpClient = null;
        HttpGet httpGet = null;
        String result = null;
        Map<String, Object> resultMap = new HashMap<String, Object>();
        try
        {
            httpClient = new SSLClient();
            url = StringUtil.canonicalPath(url);
            httpGet = new HttpGet(url);
            httpGet.setHeader("Content-Type",
                    "application/json; charset=UTF-8");
            if (StringUtils.isNotBlank(token))
            {
                httpGet.setHeader("token", token);
            }
            HttpResponse response = httpClient.execute(httpGet);
            if (response != null)
            {
                resultMap.put("statusCode",
                        response.getStatusLine().getStatusCode());
                HttpEntity resEntity = response.getEntity();
                if (resEntity != null)
                {
                    result = EntityUtils.toString(resEntity, Constant.UTF_8);
                }
                resultMap.put("result", result);
            }
        }
        catch (Exception ex)
        {
            CodeCCUtils.errorLog(LOG, "execute httpGet error!");
        }
        finally
        {
            if (httpGet != null)
            {
                httpGet.releaseConnection();
            }
            if (null != httpClient)
            {
                try
                {
                    httpClient.close();
                }
                catch (IOException e)
                {
                    CodeCCUtils.errorLog(LOG, "close http client error !");
                }
            }
        }
        return resultMap;
    }
    
    /**
     * 专门用来IV值加密密码encode之后解码,+号保留,不转为空格
     * @param content
     * @param charset
     * @param plusAsBlank
     * @return
     */
    private static String urlDecode(String content, Charset charset,
        boolean plusAsBlank)
    {
        if (content == null)
        {
            return null;
        }
        ByteBuffer bb = ByteBuffer.allocate(content.length());
        for (CharBuffer cb = CharBuffer.wrap(content); cb.hasRemaining();)
        {
            char c = cb.get();
            if (c == '%' && cb.remaining() >= 2)
            {
                char uc = cb.get();
                char lc = cb.get();
                int u = Character.digit(uc, 16);
                int l = Character.digit(lc, 16);
                if (u != -1 && l != -1)
                {
                    bb.put((byte) ((u << 4) + l));
                }
                else
                {
                    bb.put((byte) 37);
                    bb.put((byte) uc);
                    bb.put((byte) lc);
                }
            }
            else if (plusAsBlank && c == '+')
            {
                bb.put((byte) 32);
            }
            else
            {
                bb.put((byte) c);
            }
        }
        
        bb.flip();
        return charset.decode(bb).toString();
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param content
     * @param charset
     * @return
     * @see [类、类#方法、类#成员]
     */
    public static String decodeFormFields(String content, String charset)
    {
        if (content == null)
        {
            return null;
        }
        else
        {
            return urlDecode(content,
                    charset == null ? Consts.UTF_8 : Charset.forName(charset),
                    false);
        }
    }
    
    //机机接口调用无需request参数,特定用户登录token校验即可
    public static String doHttpPost(String url, String reqBodyStr)
    {
        String token = getToken();
        Map<String, Object> resMap = doHttpPost2(url, reqBodyStr, token);
        String status = ObjectUtils.toString(resMap.get("statusCode"));
        if ("302".equals(status)) //token失效，重新调用一次
        {
            token = getLoginToken();
            resMap = doHttpPost2(url, reqBodyStr, token);
        }
        if (!"200".equals(status) && !"302".equals(status)) //200, 302之外的其它状态码
        {
            CodeCCUtils.errorLog(LOG, "do http post get an error status code!");
            return "";
        }
        return ObjectUtils.toString(resMap.get("result"));
    }
    
    private static Map<String, Object> doHttpPost2(String url,
        String reqBodyStr, String token)
    {
        Map<String, Object> resultMap = new HashMap<String, Object>();
        CloseableHttpClient httpclient = null;
        String postResStr = null;
        HttpPost httpPost = null;
        try
        {
            httpclient = new SSLClient();
            url = StringUtil.canonicalPath(url);
            httpPost = new HttpPost(url);
            StringEntity s = new StringEntity(SecurityString.filter(reqBodyStr),
                    Constant.UTF_8);
            s.setContentType("application/json");
            httpPost.setEntity(s);
            
            //连接超时设置，2分钟
            RequestConfig reqConfig = RequestConfig.custom()
                    .setSocketTimeout(120000)
                    .setConnectTimeout(120000)
                    .build();
            httpPost.setConfig(reqConfig);
            //鉴权加入，将token设置到header中
            httpPost.setHeader("token", token);
            
            HttpResponse resp = httpclient.execute(httpPost);
            
            int statusCode = resp.getStatusLine().getStatusCode();
            resultMap.put("statusCode", statusCode);
            HttpEntity respEntity = resp.getEntity();
            if (respEntity != null)
            {
                postResStr = EntityUtils.toString(respEntity, Constant.UTF_8);
            }
            resultMap.put("result", postResStr);
            
        }
        catch (Exception e)
        {
            CodeCCUtils.errorLog(LOG,
                    "do http post error: " + ", reqBodyStr: ",
                    e);
        }
        finally
        {
            if (httpPost != null)
            {
                httpPost.releaseConnection();
            }
            if (httpclient != null)
            {
                try
                {
                    httpclient.close();
                }
                catch (IOException e)
                {
                    CodeCCUtils.errorLog(LOG, "close http client error !");
                }
            }
        }
        return resultMap;
    }
    
    public static String doHttpPut(String url, String reqBodyStr)
    {
        String putToken = getToken();
        Map<String, Object> putMap = doHttpPut2(url, reqBodyStr, putToken);
        String stsCode = ObjectUtils.toString(putMap.get("statusCode"));
        if ("302".equals(stsCode))
        {
            putToken = getLoginToken();
            putMap = doHttpPut2(url, reqBodyStr, putToken);
        }
        if (!"200".equals(stsCode) && !"302".equals(stsCode))
        {
            CodeCCUtils.errorLog(LOG, "do http put get an error status code!");
            return "";
        }
        return ObjectUtils.toString(putMap.get("result"));
    }
    
    private static Map<String, Object> doHttpPut2(String url, String reqBodyStr,
        String token)
    {
        Map<String, Object> doputMap = new HashMap<String, Object>();
        String putRes = null;
        CloseableHttpClient putClient = null;
        HttpPut method = null;
        try
        {
            if (reqBodyStr == null)
            {
                reqBodyStr = "";
            }
            putClient = new SSLClient();
            url = StringUtil.canonicalPath(url);
            method = new HttpPut(url);
            StringEntity s = new StringEntity(SecurityString.filter(reqBodyStr),
                    Constant.UTF_8);
            method.setEntity(s);
            s.setContentType("application/json");
            //鉴权加入
            method.setHeader("token", token);
            
            HttpResponse resp = putClient.execute(method);
            int stsCode = resp.getStatusLine().getStatusCode();
            doputMap.put("statusCode", stsCode);
            HttpEntity respEntity = resp.getEntity();
            if (respEntity != null)
            {
                putRes = EntityUtils.toString(respEntity, Constant.UTF_8);
            }
            doputMap.put("result", putRes);
        }
        catch (Exception e)
        {
            CodeCCUtils.errorLog(LOG, "doHttpPut2 method error", null);
        }
        finally
        {
            if (method != null)
            {
                method.releaseConnection();
            }
            if (putClient != null)
            {
                try
                {
                    putClient.close();
                }
                catch (IOException e)
                {
                    CodeCCUtils.errorLog(LOG, "close http put client error !");
                }
            }
        }
        
        return doputMap;
    }
    
    public static String doHttpDelete(String url)
    {
        String delToken = getToken();
        Map<String, Object> rsMap = doHttpDelete2(url, delToken);
        String statusCode = ObjectUtils.toString(rsMap.get("statusCode"));
        if ("302".equals(statusCode))
        {
            delToken = getLoginToken();
            rsMap = doHttpDelete2(url, delToken);
        }
        if (!"302".equals(statusCode) && !"200".equals(statusCode))
        {
            CodeCCUtils.errorLog(LOG,
                    "do http delete get an error status code!");
            return "";
        }
        
        return ObjectUtils.toString(rsMap.get("result"));
    }
    
    private static Map<String, Object> doHttpDelete2(String url,
        String delToken)
    {
        Map<String, Object> delMap = new HashMap<String, Object>();
        String doDelRes = null;
        CloseableHttpClient delClient = null;
        HttpDelete method = null;
        try
        {
            delClient = new SSLClient();
            // 对 url 进行特殊字符处理
            url = StringUtil.canonicalPath(url);
            // 构造 delete 请求
            method = new HttpDelete(url);
            // 把token设置到请求头
            method.setHeader("token", delToken);
            
            HttpResponse resp = delClient.execute(method);
            // 获取状态码
            int stsCode = resp.getStatusLine().getStatusCode();
            delMap.put("statusCode", stsCode);
            HttpEntity respEntity = resp.getEntity();
            if (respEntity != null)
            {
                doDelRes = EntityUtils.toString(respEntity, Constant.UTF_8);
            }
            delMap.put("result", doDelRes);
        }
        catch (Exception e)
        {
            CodeCCUtils.errorLog(LOG, "doHttpDelete2 method error", e);
        }
        finally
        {
            if (method != null)
            {
                method.releaseConnection();
            }
            if (delClient != null)
            {
                try
                {
                    delClient.close();
                }
                catch (IOException e)
                {
                    CodeCCUtils.errorLog(LOG,
                            "close http delete client error !");
                }
            }
        }
        return delMap;
    }
    
}
