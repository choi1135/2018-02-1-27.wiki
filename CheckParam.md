package com.huawei.netcare.lite.common.util;

import java.util.List;

import org.apache.commons.collections.CollectionUtils;
import org.apache.commons.lang.StringUtils;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.huawei.netcare.lib.util.CodeCCUtils;
import com.huawei.netcare.lite.common.constant.Constant;
import com.huawei.netcare.lite.common.exception.ErrorCode;
import com.huawei.netcare.lite.common.exception.SystemException;

import net.sf.json.JSONArray;
import net.sf.json.JSONException;
import net.sf.json.JSONObject;

/**
 * 
 * 公共参数校验类
 
 */
public abstract class CheckParam
{
    private static final Logger LOG = LoggerFactory.getLogger(CheckParam.class);
    
    private CheckParam()
    {
    }
    
    /**
     * <校验对象是否为null>
     * <功能详细描述>
     * @param arg
     * @see [类、类#方法、类#成员]
     */
    public static void notNull(Object arg)
    {
        notNull(arg, "param should not be null!");
    }
    
    public static void notNull(Object arg, String msg)
    {
        if (null == arg)
        {
            throw new SystemException(ErrorCode.PARAM_ISBLANK, msg);
        }
    }
    
    /**
     * <校验是否为true>
     * <功能详细描述>
     * @param arg
     * @see [类、类#方法、类#成员]
     */
    public static void notFalse(boolean arg)
    {
        notFalse(arg, "param should be \"true\"!");
    }
    
    public static void notFalse(boolean arg, String msg)
    {
        if (!arg)
        {
            throw new SystemException(ErrorCode.PARAM_ILLEGAL, msg);
        }
    }
    
    /**
     * <校验字符串是否为空>
     * <功能详细描述>
     * @param arg
     * @see [类、类#方法、类#成员]
     */
    public static void notBlank(String arg)
    {
        notBlank(arg, "param should not be blank!");
    }
    
    public static void notBlank(String arg, String msg)
    {
        if (StringUtils.isBlank(arg))
        {
            throw new SystemException(ErrorCode.PARAM_ISBLANK, msg);
        }
    }
    
    /**
     * <校验List是否为空>
     * <功能详细描述>
     * @param args
     * @see [类、类#方法、类#成员]
     */
    public static void notEmpty(List<?> args)
    {
        notEmpty(args, "param is null");
    }
    
    public static void notEmpty(List<?> args, String msg)
    {
        if (CollectionUtils.isEmpty(args))
        {
            throw new SystemException(ErrorCode.PARAM_ISBLANK, msg);
        }
    }
    
    /**
     * <校验是否大于0>
     * <功能详细描述>
     * @param num
     * @see [类、类#方法、类#成员]
     */
    public static void positive(int num)
    {
        positive(num, "param should > 0");
    }
    
    public static void positive(int num, String msg)
    {
        if (num <= 0)
        {
            throw new SystemException(ErrorCode.PARAM_ILLEGAL, msg);
        }
    }
    
    /**
     * <主动抛出异常>
     * <功能详细描述>
     * @param msg
     * @see [类、类#方法、类#成员]
     */
    public static void throwsException(String msg)
    {
        throwsException(ErrorCode.UNKNOWEN_EXCEPTION, msg);
    }
    
    public static void throwsException(ErrorCode code, String msg)
    {
        throw new SystemException(code, msg);
    }
    
    /**
     * <验证邮箱格式>
     * <功能详细描述>
     * @param email
     * @return
     * @see [类、类#方法、类#成员]
     */
    public static boolean checkEmail(String email)
    {
        String regex = "[-_A-Za-z0-9.]+@([_A-Za-z0-9]+.)+[A-Za-z0-9]{2,3}";
        return email.matches(regex);
    }
    
    /**
     * <校验语种> <br>
     * <如果语种为空、或者不等于zh/en，则返回默认值（英文en）>
     * @argument currentLang
     * @return [参数说明]
     *
     * @author l00221847 [李昀晟]
     * @date 2014-7-30 
     * @version  V100R005C10
     */
    public static String validateLang(String language)
    {
        if (StringUtils.isBlank(language) || !(StringUtils
                .equalsIgnoreCase(language, Constant.LANGUAGE_ZH_CN)
                || StringUtils.equalsIgnoreCase(language,
                        Constant.LANGUAGE_EN_US)))
        {
            language = Constant.LANGUAGE_EN_US;
        }
        
        return language.toLowerCase();
    }
    
    /**
     * <是否是json格式参数>
     * <解析jsonParams参数推荐使用JSONUtil>
     * @argument jsonStr
     * @return [参数说明]
     *
     * @return JSONObject [返回类型说明]
     * @exception throws [违例类型] [违例说明]
     * @see [类、类#方法、类#成员]
     */
    public static boolean validateJson(String jsonStr)
    {
        boolean flag = false;
        if(StringUtils.isBlank(jsonStr))
        {
            CodeCCUtils.errorLog(LOG, "validateJson jsonParam is null.");
            return flag;
        }
        
        // 解析参数
        try
        {
            JSONObject.fromObject(jsonStr);
            flag = true;
        }
        catch (JSONException e)
        {
            try
            {
                JSONArray.fromObject(jsonStr);
                flag = true;
            }
            catch (JSONException e1)
            {
                CodeCCUtils.errorLog(LOG, "the param is not json.");
                flag = false;
            }
        }
        
        return flag;
    }
    
    /**
     * 验证数字
     * @param value
     * @return
     */
    public static boolean isInteger(String value)
    {
        notBlank(value);
        try
        {
            Integer.parseInt(value);
            return true;
        }
        catch (NumberFormatException e)
        {
            throw new SystemException(ErrorCode.PARAM_ILLEGAL,
                    "value is not isInteger");
        }
    }
    
    /**
     * <校验字符串是否超长，超长自动截断。>
     * <功能详细描述>
     * @param str
     * @param maxLength
     * @return [参数说明]
     *
     * @author p00288684
     * @dateTime 2017年11月28日 下午4:55:14
     */
    public static String validateStrLength(String str, int maxLength)
    {
        if(StringUtils.isBlank(str))
        {
            return str;
        }
        str = StringUtils.trim(str);
        if(StringUtils.length(str) > maxLength)
        {
            return StringUtils.substring(str, 0, maxLength);
        }
        return str;
    }
    
    public static boolean checkIp(String ip)
    {
        boolean flag = false;
        if(StringUtils.isNotBlank(ip))
        {
            String regex = "^(1\\d{2}|2[0-4]\\d|25[0-5]|[1-9]\\d|[1-9])\\."
                + "(1\\d{2}|2[0-4]\\d|25[0-5]|[1-9]\\d|\\d)\\."
                + "(1\\d{2}|2[0-4]\\d|25[0-5]|[1-9]\\d|\\d)\\."
                + "(1\\d{2}|2[0-4]\\d|25[0-5]|[1-9]\\d|\\d)$";
            flag = ip.matches(regex);
        }
        return flag;
    }
}
